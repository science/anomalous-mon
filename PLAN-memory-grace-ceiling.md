# PLAN: Memory-growth grace periods get a size ceiling (and actually match)

> **Status: Implemented** (2026-11-21) — `_mem_growth_rule`, `_mem_prog_name`
> and `_mem_parse_sample` in `lib/memory-monitor.sh`. Config is
> `MEM_GROWTH_OVERRIDES` + `MEM_GROWTH_GRACE_CEILING_MB` in
> `etc/anomalous-mon.conf`. Tests are the "Grace ceiling + program-name
> matching" block in the Memory Monitor section of `test/test-anomalous-mon.sh`
> (8 new checks). Shipped as designed below.
>
> **Implementation note — a `set -e` trap caught by the suite.** The first
> draft ended the over-ceiling branch of `_mem_growth_rule` with
> `(( cycles < default )) && _MEM_RULE_CYCLES=…`. When the override is looser
> than the default (the normal case, e.g. Firefox's 20 vs 5), that test is
> false, so the function returned 1. `bin/anomalous-mon` runs under
> `set -euo pipefail`, so this would have aborted the whole monitoring cycle at
> exactly the moment a sheltered process crossed its ceiling: the case this
> change exists for. The ceiling test died on it (the suite also runs under
> `set -e`). It now uses an explicit `if` plus `return 0`.
>
> **Checked against the live machine:** a real Firefox tab resolves to the
> `firefox-bin` key, the main browser process (`/usr/bin/firefox`) to
> `firefox`, and the dev-1 VM's `qemu-system-x86` to `qemu-system-x86_64`. Each
> gets its grace period below its ceiling and the default 5 cycles above it.

## Context — the incident that motivated it

On **2026-11-21 at 18:45** the memory monitor's runaway-growth check (Signal B,
see `PLAN-memory-monitor.md`) fired:

```
Runaway memory: Isolated (pid 41783) at 2.9 GB and climbing
(+501 MB last cycle, 5 cycles) — about to OOM?
```

PID 41783 was a Firefox tab process (kernel name `Isolated Web Co`, command
line `/usr/lib/firefox/firefox-bin -contentproc … tab`). It was hosting
consumer recipe sites. By the time we looked, about 13 minutes later:

- Its RSS was 5.5 GB, and its peak (`VmHWM`) was 7.0 GB, almost all of it
  anonymous heap.
- It was using about 80% of one core, steadily: 23 minutes of CPU time in a
  44-minute lifetime.
- System headroom was down to 4.9 GB of available RAM, with 11 GB already in
  swap.

Closing the recipe tabs killed the process, and available RAM went back to
10 GB. The likely cause is ad and tracking code leaking memory. Ad slots that
refresh every 30–60 seconds load a new iframe and new scripts each time, and
when the old ones aren't freed the tab grows without limit. That fits the
steady ~500 MB/cycle climb with constant CPU use. The site isn't monetizing
the memory. It's a side effect of code that's paid per impression and has no
incentive to clean up after itself.

## What was wrong — the alert fired for the wrong reason

The config gives Firefox a long grace period:

```bash
declare -A MEM_GROWTH_OVERRIDES=(
    [firefox]=20
    [firefox-bin]=20
    [qemu-system-x86_64]=30
)
```

None of these entries has ever matched anything:

1. **Firefox tabs.** The sampler takes the process name from the `Name:` line
   of `/proc/<pid>/status`, which is the kernel's `comm` field. Firefox renames
   its child processes there: `Isolated Web Co`, `Web Content`,
   `RDD Process`, `Privileged Cont`, and so on. On top of that, the awk sampler
   kept only the first word (`$2`), so the monitor saw `Isolated`. That's the
   name in the alert.
2. **qemu.** The kernel truncates `comm` to 15 characters, so
   `qemu-system-x86_64` shows up as `qemu-system-x86`. The VM override never
   matched either.

So Firefox tabs were judged by the default 5-cycle rule. That turned out to be
the right call this time: if the override had matched, the alert would have
come about 15 minutes later, with the tab near 10 GB.

## The real requirement

The grace period exists because a browser tab or VM legitimately grows for a
while: a heavy page loading, a long browsing session, a VM filling toward its
configured RAM. That growth has a natural size. Going from nothing to 1–2 GB is
a heavy page opening. Going from 3 GB to 7 GB in a few minutes is a leak no
matter which program is doing it.

So **the grace period should depend on how large the process already is.**

## Design

### 1. Overrides carry a size ceiling

The override value grows an optional second field:

```bash
declare -A MEM_GROWTH_OVERRIDES=(
    [firefox]="20:3072"            # 20 cycles while under 3 GB
    [firefox-bin]="20:3072"
    [qemu-system-x86_64]="30:13312"
)
MEM_GROWTH_GRACE_CEILING_MB=4096   # ceiling for entries that don't give one
```

- `cycles:ceiling_mb`. While the process's RSS is **below** the ceiling, the
  override's cycle count applies.
- At or **above** the ceiling, the grace period is gone. The process is held
  to the default rule, `MEM_GROWTH_CYCLES`. Precisely, it gets the *stricter*
  of the two (`min(override, default)`), so an override written to make
  something alert *faster* is never loosened by crossing its ceiling.
- A bare `cycles` value (the old format) still works. Its ceiling is
  `MEM_GROWTH_GRACE_CEILING_MB`, default 4096. There is deliberately no way to
  say "no ceiling". If a program really needs one, give it a large number, so
  the decision is written down.
- The growth streak counts all consecutive growing cycles, whether they
  happened below or above the ceiling. A tab that has grown for 7 cycles and
  then crosses 3 GB alerts on the tick it crosses. That's intended: at that
  point it is both large and has been climbing for 7 minutes.
- The alert says when the ceiling was the reason, for example
  `… past the 3.0 GB grace ceiling for firefox-bin`. That way the alert
  explains why a normally tolerated program alerted.

Ceilings chosen:

- **Firefox, 3 GB.** A single tab above 3 GB is abnormal. The busiest
  long-lived tabs on this machine sit at 1.3–2.4 GB after two days. The main
  browser process (2.4 GB after two days) also falls under the `firefox` key.
  The streak requirement still applies to it, so a slow climb past 3 GB
  doesn't alert, only a sustained 150 MB/min climb.
- **qemu, 13 GB.** The largest incus VM here (`dev-1`) is configured with
  12 GiB, so its qemu process can legitimately approach about 12.5 GB.
  Growth past 13 GB isn't the guest filling its RAM.

### 2. Overrides match on the program, not only the kernel name

The override lookup tries two names, in order:

1. **The program name**: the basename of `argv[0]` from
   `/proc/<pid>/cmdline`, cut at the first space (some programs rewrite their
   command line into a single space-separated string). For a Firefox tab this
   is `firefox-bin`. For the main browser process it's `firefox` (launched as
   `/usr/bin/firefox`). For the VM it's `qemu-system-x86_64`, which avoids the
   15-character truncation.
2. **The kernel name** (`comm`), as before, now kept whole. Existing entries
   keyed on `comm` keep working.

The command line is read only for processes that are both above the size
floor and currently growing, which is a handful per tick at most. Before this
change, the override lookup ran in a subshell for every process on the
machine, every cycle. Now it runs only for those few candidates and doesn't
spawn a subshell.

`_MEM_PROC_ROOT` (the existing fake-`/proc` test seam) also covers the
`cmdline` read, so tests can supply a fake command line.

### 3. The full kernel name is kept and shown

- The sampler keeps the whole `Name:` value (`Isolated Web Co`, not
  `Isolated`).
- The sample parser reads the name as the rest of the `proc` line, so
  multi-word names survive.
- `:` in a name is replaced with `_`, because `:` is the state file's field
  separator.
- When the program name differs from the kernel name, the alert shows both:
  `Runaway memory: Isolated Web Co [firefox-bin] (pid 41783) …`.

The notification group stays `mem:runaway:<kernel name>`, so successive
bubbles for the same kind of process still replace each other.

## Tests (mocked suite)

- Sampler keeps a multi-word kernel name (fake `/proc`).
- Override matched by program name when the kernel name differs: a fake
  `Isolated Web Co` with `cmdline` argv0 `firefox-bin` and a `20:3072`
  override grows for 6 cycles under 3 GB and does not alert.
- Ceiling: the same process growing past 3 GB alerts on the tick it crosses,
  not before, and the message names the ceiling.
- A bare-cycles override inherits `MEM_GROWTH_GRACE_CEILING_MB`.
- An override stricter than the default stays strict above its ceiling.
- The alert shows `kernel-name [program]` when they differ.
- Existing tests (kernel-name match, floor, streak reset, pressure) keep
  passing unchanged.

The test harness points `_MEM_PROC_ROOT` at an empty directory by default, so
mocked PIDs never read the real `/proc/<pid>/cmdline` of whatever process
happens to have that number on the test machine.
