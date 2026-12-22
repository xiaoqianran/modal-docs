<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒状态

`Sandbox` 生命周期的快照，由 `Sandbox.status()` 返回。

对于生命周期决策，首选谓词 `isRunning` 和 `terminatedWithError`：它们的
含义与新状态保持相同，并添加终止原因。

要检查特定状态或终止原因，请比较 `state` 或 `terminationReason`，
例如`status.terminationReason === "preempted"`。这些值与此版本最接近
SDK识别。

`stateName` 和 `terminationReasonName` 保存报告的值，该值可能比
这个SDK。使用它们进行显示和记录。

`since` 是沙盒进入当前状态的时间，例如当它准备好或当它
终止。 `deadline` 仅在沙盒终止时设置：此时沙盒将终止
如果到那时还没有退出，就会被杀死。

```typescript
interface SandboxStatus {
  state: SandboxState;
  /**
   * The state as reported, e.g. `"ready"`. Use `state` for lifecycle decisions so your application
   * doesn't break when the server reports newer states than this SDK. Use `stateName` for display
   * and logging.
   */
  stateName: string;
  /**
   * Why the Sandbox is terminating or terminated, or `"unknown"` if no reason was reported.
   * Undefined in other states.
   */
  terminationReason?: SandboxTerminationReason;
  /**
   * The reason as reported, e.g. `"timeout"`. Use `terminationReason` for lifecycle decisions so
   * your application doesn't break when the server reports newer reasons than this SDK. Use
   * `terminationReasonName` for display and logging.
   */
  terminationReasonName?: string;
  /** The process's exit code, or undefined if it isn't known. */
  exitCode?: number;
  /** Human-readable detail. */
  message?: string;
  /** When the Sandbox entered its current state. */
  since: Date;
  /**
   * When the Sandbox will be killed if it hasn't exited by then. Set only while the Sandbox is
   * terminating, and undefined otherwise.
   */
  deadline?: Date;
  /** The Sandbox's process is executing, including while terminating. */
  isRunning: boolean;
  /**
   * Once terminated: whether the Sandbox ended in error, e.g. because it exited with a non-zero
   * code or hit its timeout. Terminating it via the API or hitting its idle timeout is not an error.
   */
  terminatedWithError?: boolean;
}
```