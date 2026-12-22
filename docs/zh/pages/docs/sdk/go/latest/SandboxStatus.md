<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒状态

SandboxStatus 是 Sandbox 生命周期的快照，由 Sandbox.Status 返回。

优先选择生命周期谓词 IsRunning 和 TermulatedWithError
决定：其含义与新状态和终止原因相同
被添加。

要检查特定状态或终止原因，请比较 State 或
终止原因，例如
status.TerminationReason == SandboxTerminationReasonPreempted。这些持有
此版本的 SDK 识别的最接近的值。

StateName 和 TerminationReasonName 保存报告的值，这些值可能是
比这个 SDK 更新。使用它们进行显示和记录。

因为是沙盒进入当前状态的时间，例如当它变成
准备好或终止时。仅当沙盒运行时才设置截止日期
终止：如果此时沙盒尚未退出，则沙盒将被终止。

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