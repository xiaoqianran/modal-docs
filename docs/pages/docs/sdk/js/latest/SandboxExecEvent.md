# SandboxExecEvent

A Sandbox command execution. `command` is only the first argument (argv\[0]).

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
