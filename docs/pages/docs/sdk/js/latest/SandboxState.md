# SandboxState

Lifecycle state of a `Sandbox`.

* `"created"`: accepted, but not scheduled yet.
* `"scheduled"`: assigned to a worker.
* `"starting"`: the container is up and its entrypoint is executing.
* `"ready"`: the readiness probe is passing, or, if no readiness probe is configured, the
  Sandbox has started.
* `"terminating"`: SIGINT was sent to the Sandbox, and it is in the process of shutting down.
* `"terminated"`: no longer running.
* `"unknown"`: a state unknown to this version of the SDK. The state may have been added after
  this version.

Prefer the predicates (e.g. `isRunning`) on `SandboxStatus` for lifecycle decisions. New
states may be added, and states unknown to this version of the SDK are reported as `"unknown"`.
`SandboxStatus.stateName` holds the state as reported.

```typescript
type SandboxState =
  | "created"
  | "scheduled"
  | "starting"
  | "ready"
  | "terminating"
  | "terminated"
  | "unknown";
```
