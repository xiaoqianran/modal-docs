# SandboxState

SandboxState is the lifecycle state of a Sandbox.

Prefer the predicates (e.g. IsRunning, etc) on SandboxStatus for lifecycle
decisions. New states may be added, and states unknown to this version of
the SDK are reported as SandboxStateUnknown. SandboxStatus.StateName holds
the state as reported.

```go
type SandboxState string
```

The possible values are:

* `SandboxStateCreated` = `"created"` — SandboxStateCreated means the Sandbox was accepted but isn't scheduled yet.
* `SandboxStateScheduled` = `"scheduled"` — SandboxStateScheduled means the Sandbox was assigned to a worker.
* `SandboxStateStarting` = `"starting"` — SandboxStateStarting means the container is up and its entrypoint is executing.
* `SandboxStateReady` = `"ready"` — SandboxStateReady means the readiness probe is passing, or, if no readiness probe is configured, that the Sandbox has started.
* `SandboxStateTerminating` = `"terminating"` — SandboxStateTerminating means SIGINT was sent to the Sandbox, and it is in the process of shutting down.
* `SandboxStateTerminated` = `"terminated"` — SandboxStateTerminated means the Sandbox is no longer running.
* `SandboxStateUnknown` = `"unknown"` — SandboxStateUnknown is a state unknown to this version of the SDK. The state may have been added after this version.
