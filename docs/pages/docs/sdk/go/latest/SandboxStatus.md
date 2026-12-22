# SandboxStatus

SandboxStatus is a snapshot of a Sandbox's lifecycle, returned by Sandbox.Status.

Prefer the predicates IsRunning and TerminatedWithError for lifecycle
decisions: their meaning stays the same as new states and termination reasons
are added.

To check for a specific state or termination reason, compare State or
TerminationReason, e.g.
status.TerminationReason == SandboxTerminationReasonPreempted. These hold the
closest value this version of the SDK recognizes.

StateName and TerminationReasonName hold the values as reported, which may be
newer than this SDK. Use them for display and logging.

Since is when the Sandbox entered its current state, e.g. when it became
ready or when it terminated. Deadline is set only while the Sandbox is
terminating: it's when the Sandbox will be killed if it hasn't exited by then.

```go
type SandboxStatus struct {
	State                 SandboxState
	StateName             string                   // StateName is the state as reported, e.g. "ready". Use State for lifecycle decisions so your application doesn't break when the server reports newer states than this SDK. Use StateName for display and logging.
	TerminationReason     SandboxTerminationReason // TerminationReason is why the Sandbox is terminating or terminated, or SandboxTerminationReasonUnknown if no reason was reported. It is empty in other states.
	TerminationReasonName string                   // TerminationReasonName is the reason as reported, e.g. "timeout". Use TerminationReason for lifecycle decisions so your application doesn't break when the server reports newer reasons than this SDK. Use TerminationReasonName for display and logging.
	ExitCode              *int                     // ExitCode is the process's exit code, or nil if it isn't known.
	Message               string                   // Message is a human-readable detail, or empty if there is none.
	Since                 time.Time                // Since is when the Sandbox entered its current state.
	Deadline              *time.Time               // Deadline is when the Sandbox will be killed if it hasn't exited by then. It is set only while the Sandbox is terminating, and nil otherwise.
	IsRunning             bool                     // IsRunning reports that the Sandbox's process is executing, including while terminating.
	TerminatedWithError   *bool                    // TerminatedWithError reports, once the Sandbox has terminated, whether it ended in error, e.g. because it exited with a non-zero code or hit its timeout. Terminating it via the API or hitting its idle timeout is not an error.
}
```
