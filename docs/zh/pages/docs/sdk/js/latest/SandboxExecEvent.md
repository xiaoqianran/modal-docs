<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒执行事件

沙盒命令执行。 `command` 只是第一个参数 (argv\[0])。

```typescript
interface SandboxExecEvent {
  readonly type: "exec";
  readonly command: string;
  readonly exitCode?: number;
  readonly bytesIn?: number;
  readonly bytesStdout?: number;
  readonly bytesStderr?: number;
  readonly receivedAt: Date;
  readonly startedAt?: Date;
  readonly finishedAt?: Date;
  /** Time from start to finish, if both are known. */
  readonly durationMs?: number;
}
```