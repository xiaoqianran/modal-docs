# SandboxTerminationReason

SandboxTerminationReason is the reason why a Sandbox terminated.

New reasons may be added in the future, which may be represented to this version
of the SDK as SandboxTerminationReasonUnknown.

```go
type SandboxTerminationReason string
```

The possible values are:

* `SandboxTerminationReasonExited` = `"exited"` — SandboxTerminationReasonExited means the Sandbox exited on its own with code 0.
* `SandboxTerminationReasonFailed` = `"failed"` — SandboxTerminationReasonFailed means the Sandbox exited on its own with a non-zero code.
* `SandboxTerminationReasonStartFailed` = `"start_failed"` — SandboxTerminationReasonStartFailed means the Sandbox couldn't be set up before its command ran, e.g. because a Volume or CloudBucketMount couldn't be mounted, or the Sandbox couldn't be restored from a snapshot.
* `SandboxTerminationReasonUserTerminated` = `"user_terminated"` — SandboxTerminationReasonUserTerminated means the Sandbox was terminated via the API.
* `SandboxTerminationReasonPreempted` = `"preempted"` — SandboxTerminationReasonPreempted means the Sandbox's host was preempted by the platform.
* `SandboxTerminationReasonMemoryContention` = `"memory_contention"` — SandboxTerminationReasonMemoryContention means the Sandbox was over its memory request while its host was short on memory.
* `SandboxTerminationReasonMemoryThrashing` = `"memory_thrashing"` — SandboxTerminationReasonMemoryThrashing means the Sandbox was thrashing at its memory limit.
* `SandboxTerminationReasonMemoryLimit` = `"memory_limit"` — SandboxTerminationReasonMemoryLimit means the Sandbox was over its memory limit.
* `SandboxTerminationReasonTimeout` = `"timeout"` — SandboxTerminationReasonTimeout means the Sandbox hit its timeout.
* `SandboxTerminationReasonIdleTimeout` = `"idle_timeout"` — SandboxTerminationReasonIdleTimeout means the Sandbox hit its idle timeout while idle.
* `SandboxTerminationReasonPlatformError` = `"platform_error"` — SandboxTerminationReasonPlatformError means the Sandbox was killed due to a platform error; see SandboxStatus.Message.
* `SandboxTerminationReasonSecurityPolicy` = `"security_policy"` — SandboxTerminationReasonSecurityPolicy means the Sandbox violated a security policy.
* `SandboxTerminationReasonSpendLimit` = `"spend_limit"` — SandboxTerminationReasonSpendLimit means the Workspace or Environment reached its spend limit.
* `SandboxTerminationReasonAppStopped` = `"app_stopped"` — SandboxTerminationReasonAppStopped means the Sandbox's App was stopped.
* `SandboxTerminationReasonSchedulingTimeout` = `"scheduling_timeout"` — SandboxTerminationReasonSchedulingTimeout means the Sandbox wasn't scheduled in time, e.g. because no capacity was available.
* `SandboxTerminationReasonUnknown` = `"unknown"` — SandboxTerminationReasonUnknown means the reason wasn't reported, or is a reason added after this version of the SDK.
