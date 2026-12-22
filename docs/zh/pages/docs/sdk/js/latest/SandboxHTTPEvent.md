<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒HTTPEvent

沙箱收到的 HTTP 请求。 `path` 排除查询字符串。

```typescript
interface SandboxHTTPEvent {
  readonly type: "http";
  readonly method: string;
  readonly path: string;
  readonly statusCode?: number;
  /** The client's IP address, if recorded and valid. */
  readonly sourceIp?: string;
  readonly port: number;
  readonly bytesIn?: number;
  readonly bytesOut?: number;
  readonly receivedAt: Date;
  readonly connectedAt?: Date;
  readonly upgradedAt?: Date;
  readonly finishedAt?: Date;
  /** Time from receipt to finish, if finished. */
  readonly durationMs?: number;
  /** Whether the request was upgraded to a WebSocket connection. */
  readonly websocket: boolean;
}
```