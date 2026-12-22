<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱终止原因

`Sandbox`终止的原因。

* `"exited"`：自行退出，代码为 0。
* `"failed"`：以非零代码自行退出。
* `"start_failed"`：在命令运行之前无法设置，例如因为卷或
  无法挂载 CloudBucketMount，或者无法从快照恢复 Sandbox。
* `"user_terminated"`：通过API终止。
* `"preempted"`：其主机被平台抢占。
* `"memory_contention"`：当主机内存不足时，超过其内存请求。
* `"memory_thrashing"`：在内存限制下颠簸。* `"memory_limit"`：超出其内存限制。
* `"timeout"`：超时。
* `"idle_timeout"`：空闲时达到空闲超时。
* `"platform_error"`：由于平台错误而被杀死；参见`SandboxStatus.message`。
* `"security_policy"`：违反安全策略。
* `"spend_limit"`：工作空间或环境达到其支出限制。
* `"app_stopped"`：其应用程序已停止。
* `"scheduling_timeout"`: 没有及时安排，例如因为没有可用的容量。
* `"unknown"`：未报告原因，或者是该版本SDK后添加的原因。

将来可能会添加新的原因，对此版本的 SDK 可能表示为
`"unknown"`。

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