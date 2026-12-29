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

## Patch: crash detectors only

`AwsKSCrashInstrumentation` installs KSCrash without its Watchdog and Termination
monitors, and drops any report they left on disk, marked `TC PATCH`. Mach
exceptions, signals, C++ and Objective-C exceptions still report.

KSCrash 2.6 turns both monitors on by default. aws-otel-swift 1.1.0 was built
against 2.4.0, which predates them, but allows any 2.x. Neither one sees what
ended the process:

- Watchdog writes a fatal hang report (EXC_CRASH / SIGKILL / `0x8badf00d`) once
  the main thread has been blocked for 250 ms and deletes it when the hang ends.
  A process that ends during a short stall, for any reason, arrives as a crash.
- Termination writes a threadless SIGKILL report for a run that ended without an
  exit it recognizes, which includes every app-switcher swipe. Upstream considers
  that intended (kstenerud/KSCrash#915).

In Tennis Channel prod these two monitors wrote most of the reports counted as
crashes. Without them the rate agrees with App Store Connect's.

The cost: a hang the user sees and the process dies in no longer reports, nor
does a memory, CPU or thermal kill. Xcode Organizer and MetricKit report those
from iOS's own records. `device.hang` comes from `AwsHangInstrumentation`, not
KSCrash, and still reports every hang that ends.

This replaces the `1.1.0-tc.1` to `-tc.8` patches that filtered those reports one
shape at a time (unexplained and low battery terminations, orphaned and pre-main
hang reports).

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

Drop a patch once upstream covers it: the crash detectors one when aws-otel-swift
leaves those monitors off or exposes KSCrash's monitor configuration, the
URLSession one when it exposes `delegateClassesToInstrument` or stops scanning at
`+load`, the hang one when upstream stops counting time the app is not in the
foreground.
Switch `apps/tc-mobile` back to upstream when none are left.
