# Tennis Channel fork

Fork of [aws-observability/aws-otel-swift](https://github.com/aws-observability/aws-otel-swift),
used by `apps/tc-mobile` in TennisChannel/TennisChannel.

Each `tc/<upstream version>` branch is the upstream tag plus the patches below,
one commit each. Its release tag is `<upstream version>-tc.<n>` (`1.1.0-tc.1` =
upstream `1.1.0` + patch, first revision).

## Patch: URLSession delegate classes

`telemetry.network.delegateClasses` in `aws_config.json` names the URLSession
delegate classes to instrument; it is passed to opentelemetry-swift's
`URLSessionInstrumentationConfiguration.delegateClassesToInstrument`. Marked
`TC PATCH`.

Without it, `URLSessionInstrumentation` finds delegate classes by calling
`objc_getClassList` and copying the method list of every class in the process
(~78k on iOS 26). The agent initializes from `+load`, so that scan runs before
`main` on every cold start: 435-684 ms in a Release build on an M-series
simulator, against ~50 ms for the rest of the agent's init. Leaving the key out
keeps upstream behavior.

## Patch: KSCrash unexplained terminations

`AwsKSCrashInstrumentation.processStoredCrashes` drops KSCrash reports whose
`crash.error.termination_reason` is `"unexplained"` and whose
`system.application_stats.user_perceptible` is false, marked `TC PATCH`. A
follow-up commit also drops unexplained reports still in `startup`/`launching`
whose `task_role` is not `FOREGROUND_APPLICATION`: a process the system launched
in the background and killed before it reached the foreground. KSCrash counts
those states as perceptible because a tapped launch is; a tapped launch keeps the
foreground role and still reports.

KSCrash 2.6 added a Termination monitor, on by default, that writes a threadless
SIGKILL report for any previous run that ended without a clean exit and was not
a crash, hang, OS/app upgrade, reboot or resource kill. A suspended iOS app gets
no notice before it is killed, so every app-switcher swipe and every reclaim of a
suspended app arrives as a crash (`0 (SIGKILL) detected at unknown location`).
aws-otel-swift 1.1.0 was built against KSCrash 2.4.0, which predates the
monitor, but allows any 2.x, so apps resolve 2.6 and forward these as
`device.crash`.

`1.1.0-tc.8` drops every `"unexplained"` report, perceptible or not. A swipe
from the app switcher kills the app while it is still active or deactivating, so
its report says `user_perceptible: true`, `app_transition_state: "active"` and
`task_role: FOREGROUND_APPLICATION`, the same as a death in use. Tennis Channel
prod saw 18 of those in the 30 days to 2026-12-07, 16 from one device; RUM showed
`WillResignActive` on Live with no `DidEnterBackground` before 13 of them and a
relaunch seconds later, and the rest fit a swipe made inside RUM's 5 s export
batch. A crash, signal, exception or hang writes its own report, so an
unexplained report is a SIGKILL no handler saw and carries no stack: dropping it
loses at most a count of uncatchable kills (a jetsam spike between resource
samples, `EXC_GUARD`), which App Store Connect and MetricKit still report.
Upstream considers these reports intended and expects consumers to drop them
(kstenerud/KSCrash#915, closed 2026-09-22).

The termination reports that remain (`memory_limit`, `memory_pressure`, `cpu`,
`thermal`) are sent with the message `Terminated by iOS (<reason>)`. The Apple
format has no line for the reason, so every one used to read `0 (SIGKILL)
detected at unknown location`, like the reports dropped above.

## Patch: foreground-only hangs

`AwsHangInstrumentation` counts main-thread time toward a hang only while the
app is in the foreground, marked `TC PATCH`. `willResignActive` and
`didEnterBackground` end the counted part of the current run loop pass, no pass
starts counting while the app is away, and `willEnterForeground` or
`didBecomeActive` starts counting again from that moment.

Upstream times every pass from `afterWaiting` to `beforeWaiting` regardless of
app state. In Tennis Channel prod data, about half of all `device.hang` spans
were the pass that takes the app out of the foreground (a system-only FrontBoard
scene-update wait), and most of the rest of the long ones ran while the app was
backgrounded (background audio, PiP, background launches). Two passes blocked
when the user left were suspended mid-pass and reported as 40-minute and 3.8-hour
hangs. None of these is visible to the user.

## Patch: orphaned hang reports

`AwsKSCrashInstrumentation` registers a KSCrash hang observer and deletes a
Watchdog hang report that is still on disk after its hang ended, marked
`TC PATCH`. Needs KSCrash 2.6, so `Package.swift` requires `2.6.0` or later.

KSCrash's Watchdog monitor writes a fatal hang report (EXC_CRASH / SIGKILL /
`0x8badf00d`) once the main thread has been blocked for 250 ms and deletes it
when the hang ends. If the hang ends while the watchdog thread is still writing,
the main thread clears the hang before the report's path is attached and the
watchdog thread discards the hang without deleting the file
(`populateReportForCurrentHang`, "hang changed during report population"). The
next launch sends it as a crash of a process that kept running; its main thread
is parked in KSCrash's own run loop observer, waiting on the monitor's lock.
Tennis Channel prod saw two in 30 days, both followed by the same process
carrying on.

KSCrash notifies Started (watchdog thread) and Ended (main thread) for every
hang that ends, in either order. At the second of the pair KSCrash is done with
that hang and no other hang report can be in flight, so a Watchdog report from
the current run without a stitched `crash.error.hang` section is the orphan. A
hang the process dies in never gets an Ended and keeps its report.

## Patch: low battery and pre-main reports

`AwsKSCrashInstrumentation.processStoredCrashes` also drops two report shapes
that are not app crashes, marked `TC PATCH`:

- `crash.error.termination_reason` is `"low_battery"`. The Termination monitor
  injects one when the previous run's last sample had the battery at or below 1%
  and unplugged: the device shut down. Tennis Channel prod saw one on 2026-12-01,
  battery at 1% on every record up to the report, 95% at the next launch.
- A Watchdog report whose main thread (every thread with index 0) has a dyld
  frame and no UIKitCore frame, so it was written before `main` called
  `UIApplicationMain`. iOS prewarms an app that far, then suspends or discards
  the process; the watchdog counts that time as a hang and the report arrives as
  `EXC_CRASH (9) detected at unknown location` from a process the user never saw.
  Prod saw three in 30 days (2026-11-15, -11-26, -12-01), two of them from
  processes that never logged anything. Other monitors' pre-main reports (a
  signal or exception in `+load`) are real and still reported, and a tapped
  launch that hangs before `main` and is killed still reaches App Store Connect
  as Apple's own `0x8badf00d` report.

## Upgrading

```
git fetch https://github.com/aws-observability/aws-otel-swift.git --tags
git checkout -b tc/<new> <new>
git cherry-pick <each patch commit from the previous tc/ branch>
git tag <new>-tc.1 && git push origin tc/<new> <new>-tc.1
```

Then point `apps/tc-mobile` at the new tag (project + workspace
`Package.resolved`).

## Retiring

Drop a patch once upstream covers it: the KSCrash one when aws-otel-swift
filters these reports and names the termination reason, the URLSession
one when it exposes `delegateClassesToInstrument` or stops scanning at `+load`,
the hang one when upstream stops counting time the app is not in the foreground,
the orphaned hang report one when KSCrash deletes the report it discards, the
low battery and pre-main one when aws-otel-swift filters those reports or
exposes KSCrash's monitor configuration.
Switch `apps/tc-mobile` back to upstream when none are left.
