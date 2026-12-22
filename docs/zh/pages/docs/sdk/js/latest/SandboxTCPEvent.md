<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱TCP事件

沙箱接收到的 TCP 连接。

```typescript
interface SandboxTCPEvent {
  readonly type: "tcp";
  /** The client's IP address, if recorded and valid. */
  readonly sourceIp?: string;
  readonly port: number;
  readonly bytesIn?: number;
  readonly bytesOut?: number;
  readonly errorReason?: string;
  readonly receivedAt: Date;
  readonly connectedAt?: Date;
  readonly closedAt?: Date;
  /** Time from receipt to close, if closed. */
  readonly durationMs?: number;
}
```