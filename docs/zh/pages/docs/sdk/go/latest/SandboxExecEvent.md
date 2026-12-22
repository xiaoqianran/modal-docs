<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒执行事件

SandboxExecEvent 是沙盒命令执行。命令只是第一个
参数 (argv\[0])。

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