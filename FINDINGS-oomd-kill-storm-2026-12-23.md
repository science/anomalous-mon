# FINDINGS: systemd-oomd killed the desktop session instead of one job

**Date:** 2026-12-23. **Status:** cause found and reproduced; `systemd-oomd`
replaced by `nohang` the same day (`~/.config/yadm/hardware/nohang/`).

## Summary

An agent ran Unreal Editor under a memory limit that made it stall without being
killed. `systemd-oomd`, the service that kills a runaway job before the kernel has
to, noticed the stall and correctly chose Unreal. A bug in Ubuntu 24.04's version
then made it treat each successful kill as a failure and move to the next
candidate. It killed 18 units (services or groups of processes) in under a second,
including the message bus that Cinnamon needs.

Choosing the victim worked. Killing only the victim did not. No kernel OOM kill
appears in the system log for that window.

## Timeline (PST)

- **14:50:12** Unreal Editor 5.9.0 starts in its own scope (a group of processes
  systemd can limit), with `MemoryHigh=13G MemoryMax=15G MemorySwapMax=4G`.
- **14:51:43** It is restarted with a script that opens a MetaHuman face.
- **14:52:40** Last memory sample: Unreal 8.5 GB, machine 11.8 GB available, 15.6 GB
  of swap free.
- **14:53:12** Unreal starts building many 4096x4096 textures at once. Its log
  estimates about 1.1 GB for most of them.
- **14:53:49.43** `systemd-oomd` acts: memory pressure on the user's session was
  68.15%, over the 50% limit for more than 20 seconds. 18 units die.
- **14:53:49.47** `cinnamon-session` exits: "Lost name on bus".
- **14:53:54** The login screen appears. The user logs in, then restarts the machine.

## Cause 1: a limit that stalls instead of killing

`MemoryHigh` is a soft limit. Above it, the kernel slows the program down and
reclaims its memory, but does not kill it. `MemoryMax` is the hard limit, where the
kernel kills inside that scope only.

Unreal filled its 4 GB swap allowance and peaked at 13.2 GB. It was held just above
the soft limit and never reached the hard one. Its pressure figure was 68.85%. That
stall counts towards the whole session's pressure, which is what oomd watches. The
other 17 units it listed all showed 0.00%.

The machine as a whole was probably not short of memory: 11.8 GB was available 69
seconds earlier, and Unreal grew by less than 5 GB of RAM after that.

## Cause 2: the oomd bug

After sending the kill signal, systemd 255.4 goes through every thread in the group
and opens a handle to it with `pidfd_open()`. Kernel 6.8 allows that only for a
process's main thread, and returns "Invalid argument" for any other. So killing any
multithreaded program reports an error, although the program is dead.

`oomd_kill_by_pgscan_rate()` handles an error with `continue`, commented "Try to
find something else to kill". It went down its list until a kill reported success.

Evidence:

- oomd's log lists 18 candidates, the same 18 units that died. Unreal is first. The
  only one it reports as killed is the last, `anomalous-mon.service`, which is a
  shell script with single-threaded helpers.
- The user's service manager uses the same kill code. At the same moment it logged
  `dbus.service: Failed to kill control group ..., ignoring: Invalid argument`.
- Reproduced with throwaway user services stopped with SIGKILL: that error appeared
  for 3 of 3 with 40 extra threads, and 0 of 3 with none. All six died.
- oomd logs the error itself only at debug level, so that one link is inferred.

Fixed upstream by commit `8783355fd984` (2024-05-29), in systemd 256 and 255.8. Not
in Ubuntu's 255.4-1ubuntu8.19, the newest available on 24.04 on this date.

oomd's other rule, which acts when swap is nearly full, uses the same kill function.
Changing thresholds would not have avoided the bug.

## What the other layers did

- **`anomalous-mon`** gave no warning, and could not have been relied on to. A cycle
  takes about 66 seconds and the growth check needs five of them. oomd acts after 20
  seconds. Its after-the-fact alert was lost too: it was killed, restarted, then
  stopped at logout during its first 60-second CPU sample, and its state files are
  cleared by a restart of the machine.
- **`runcapped`** was not used. It sets `MemoryHigh` equal to `MemoryMax`, so there is
  no gap to stall in. In a small test (120 MB limit, 20 MB swap) the job was killed
  alone after 0.2 seconds.

## What changed

- `nohang` 0.2.0 replaces oomd. It acts when available RAM is nearly gone and either
  programs are stalling on memory or swap is running out too. It kills the single
  biggest process. Settings, reasons and a test that overloads a throwaway VM are in
  its module.
- `systemd-oomd` is masked (it cannot be started), and its old installer refuses to run.
- After a kill, a line is logged that `anomalous-mon` already recognises, so the user
  gets a desktop alert naming the program.
- `anomalous-mon`'s combined RAM and swap warning was raised from 2 GB to 14 GB, so that
  it comes before `nohang` acts on low swap (about 9.6 GB: 1.6 GB RAM, 8 GB swap).
  It gives no early warning of thrashing, when swap can still be mostly free.

Following the kernel's own ordering would have been wrong here. In its `oom_score`,
services in the user's session carry a penalty: `dbus` and
`pipewire` scored 800, and Unreal at 6.5 GB scored 734. The kernel's own OOM killer
uses the same score, which probably explains why the 2026-06-12 incident lost
`dbus`, the keyring and `pipewire` as well.

## Rules that follow

- To limit a job, use `runcapped`. Do not set `MemoryHigh` below `MemoryMax`,
  especially with a small `MemorySwapMax`.
- Do not turn `systemd-oomd` back on until the installed systemd has the fix.

## Why not `earlyoom`

It was installed first and replaced within hours. It can only watch how full RAM and
swap are, and neither shows thrashing (memory in active use being pushed to swap and
read straight back). In a test VM with 8 GB of RAM and 8 GB of swap:

- Two busy programs that did not fit in RAM stalled the machine about 40% of the time,
  with 79% of swap still free. A swap condition would never have been met.
- Available RAM was near 0% in that case, but also in a harmless one, where idle memory
  had been moved to swap and stalls stayed at about 11% or less.

`nohang` also reads the kernel's stall figure, which tells the two apart. It requires low
RAM as well, so a job stalled by its own limit, as in this incident, does not trigger it.

Ubuntu's `nohang` 0.2.0 dates from 2020, and we run it with two lines corrected. One
adapts it to the way Linux has calculated `oom_score` since 5.9, and matters only
because we turn on an option that is off by default. The other stops a crash when the
ZFS 2.2 module is loaded. The module's `patch-nohang` has the details.
