<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒状态

SandboxState 是 Sandbox 的生命周期状态。

优先选择 SandboxStatus 上的谓词（例如 IsRunning 等）来实现生命周期
决定。可能会添加新的状态，以及此版本未知的状态
SDK 被报告为 SandboxStateUnknown。 SandboxStatus.StateName 保持
据报道的状态。

```go
type SandboxState string
```

可能的值为：

* `SandboxStateCreated` = `"created"` — SandboxStateCreated 表示沙箱已被接受但尚未安排。
* `SandboxStateScheduled` = `"scheduled"` — SandboxStateScheduled 表示沙盒已分配给工作人员。
* `SandboxStateStarting` = `"starting"` — SandboxStateStarting 表示容器已启动并且其入口点正在执行。
* `SandboxStateReady` = `"ready"` — SandboxStateReady 表示就绪探针正在通过，或者，如果未配置就绪探针，则表示 Sandbox 已启动。
* `SandboxStateTerminating` = `"terminating"` — SandboxStateTerminate 表示 SIGINT 已发送到 Sandbox，并且正在关闭过程中。
* `SandboxStateTerminated` = `"terminated"` — SandboxStateTermminate 表示沙盒不再运行。
* `SandboxStateUnknown` = `"unknown"` — SandboxStateUnknown 是此版本 SDK 未知的状态。该状态可能是在这个版本之后添加的。