# SandboxTerminationReason

The reason why a `Sandbox` terminated.

* `"exited"`: exited on its own with code 0.
* `"failed"`: exited on its own with a non-zero code.
* `"start_failed"`: couldn't be set up before its command ran, e.g. because a Volume or
  CloudBucketMount couldn't be mounted, or the Sandbox couldn't be restored from a snapshot.
* `"user_terminated"`: terminated via the API.
* `"preempted"`: its host was preempted by the platform.
* `"memory_contention"`: over its memory request while its host was short on memory.
* `"memory_thrashing"`: thrashing at its memory limit.
* `"memory_limit"`: over its memory limit.
* `"timeout"`: hit its timeout.
* `"idle_timeout"`: hit its idle timeout while idle.
* `"platform_error"`: killed due to a platform error; see `SandboxStatus.message`.
* `"security_policy"`: violated a security policy.
* `"spend_limit"`: the Workspace or Environment reached its spend limit.
* `"app_stopped"`: its App was stopped.
* `"scheduling_timeout"`: wasn't scheduled in time, e.g. because no capacity was available.
* `"unknown"`: the reason wasn't reported, or is a reason added after this version of the SDK.

New reasons may be added in the future, which may be represented to this version of the SDK as
`"unknown"`.

```typescript
type SandboxTerminationReason =
  | "exited"
  | "failed"
  | "start_failed"
  | "user_terminated"
  | "preempted"
  | "memory_contention"
  | "memory_thrashing"
  | "memory_limit"
  | "timeout"
  | "idle_timeout"
  | "platform_error"
  | "security_policy"
  | "spend_limit"
  | "app_stopped"
  | "scheduling_timeout"
  | "unknown";
```
