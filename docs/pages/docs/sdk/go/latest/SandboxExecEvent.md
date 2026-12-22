# SandboxExecEvent

SandboxExecEvent is a Sandbox command execution. Command is only the first
argument (argv\[0]).

```go
type SandboxExecEvent struct {
	Type        SandboxEventType
	Command     string
	ExitCode    *int
	BytesIn     *int64
	BytesStdout *int64
	BytesStderr *int64
	ReceivedAt  time.Time
	StartedAt   *time.Time
	FinishedAt  *time.Time
	Duration    *time.Duration // Duration is the time from start to finish, or nil if either is unknown.
}
```
