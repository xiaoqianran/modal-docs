# SandboxHTTPEvent

An HTTP request received by a Sandbox. `path` excludes the query string.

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
