<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱终止原因

SandboxTerminationReason 是沙盒终止的原因。

将来可能会添加新的原因，这可能会体现在这个版本中
SDK 的名称为 SandboxTerminationReasonUnknown。

```go
type SandboxTerminationReason string
```

可能的值为：

* `SandboxTerminationReasonExited` = `"exited"` — SandboxTerminationReasonExited 表示沙箱自行退出，代码为 0。
* `SandboxTerminationReasonFailed` = `"failed"` — SandboxTerminationReasonFailed 表示沙箱自行退出并带有非零代码。* `SandboxTerminationReasonStartFailed` = `"start_failed"` — SandboxTerminationReasonStartFailed 表示在命令运行之前无法设置沙箱，例如因为无法安装 Volume 或 CloudBucketMount，或者无法从快照恢复 Sandbox。
* `SandboxTerminationReasonUserTerminated` = `"user_terminated"` — SandboxTerminationReasonUserTermulated 表示 Sandbox 已通过 API 终止。
* `SandboxTerminationReasonPreempted` = `"preempted"` — SandboxTerminationReasonPreempted 表示 Sandbox 的主机被平台抢占。
* `SandboxTerminationReasonMemoryContention` = `"memory_contention"` — SandboxTerminationReasonMemoryContention 表示 Sandbox 已超过其内存请求，而其主机内存不足。
* `SandboxTerminationReasonMemoryThrashing` = `"memory_thrashing"` — SandboxTerminationReasonMemoryThrashing 表示 Sandbox 正在达到其内存限制。
* `SandboxTerminationReasonMemoryLimit` = `"memory_limit"` — SandboxTerminationReasonMemoryLimit 表示 Sandbox 超出了其内存限制。
* `SandboxTerminationReasonTimeout` = `"timeout"` — SandboxTerminationReasonTimeout 表示 Sandbox 超时。
* `SandboxTerminationReasonIdleTimeout` = `"idle_timeout"` — SandboxTerminationReasonIdleTimeout 表示 Sandbox 在空闲时达到空闲超时。
* `SandboxTerminationReasonPlatformError` = `"platform_error"` — SandboxTerminationReasonPlatformError 表示 Sandbox 由于平台错误而被终止；请参阅SandboxStatus.Message。
* `SandboxTerminationReasonSecurityPolicy` = `"security_policy"` — SandboxTerminationReasonSecurityPolicy 表示 Sandbox 违反了安全策略。
* `SandboxTerminationReasonSpendLimit` = `"spend_limit"` — SandboxTerminationReasonSpendLimit 表示工作空间或环境已达到其支出限制。
* `SandboxTerminationReasonAppStopped` = `"app_stopped"` — SandboxTerminationReasonAppStopped 表示 Sandbox 的应用程序已停止。
* `SandboxTerminationReasonSchedulingTimeout` = `"scheduling_timeout"` — SandboxTerminationReasonSchedulingTimeout 表示 Sandbox 未及时安排，例如因为没有可用的容量。
* `SandboxTerminationReasonUnknown` = `"unknown"` — SandboxTerminationReasonUnknown 表示未报告原因，或者是此版本 SDK 后添加的原因。