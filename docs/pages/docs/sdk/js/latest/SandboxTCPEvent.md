# SandboxTCPEvent

A TCP connection received by a Sandbox.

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
