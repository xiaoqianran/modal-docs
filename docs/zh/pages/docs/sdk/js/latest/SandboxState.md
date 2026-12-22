<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒状态

`Sandbox` 的生命周期状态。

* `"created"`：已接受，但尚未安排。
* `"scheduled"`：分配给工人。
* `"starting"`：容器已启动并且其入口点正在执行。
* `"ready"`：就绪探针正在通过，或者，如果没有配置就绪探针，则
  沙盒已启动。
* `"terminating"`：SIGINT 已发送至沙盒，沙盒正在关闭过程中。
* `"terminated"`：不再运行。
* `"unknown"`：该版本SDK未知的状态。该状态可能是在之后添加的
  这个版本。

优先选择 `SandboxStatus` 上的谓词（例如 `isRunning`）来进行生命周期决策。新
可能会添加状态，此版本的 SDK 未知的状态将报告为 `"unknown"`。
`SandboxStatus.stateName` 保持报告的状态。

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