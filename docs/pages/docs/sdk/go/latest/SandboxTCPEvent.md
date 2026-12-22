# SandboxTCPEvent

```go
type SandboxTCPEvent struct {
	Type        SandboxEventType
	SourceIP    string // SourceIP is the client's IP address, or empty if unavailable.
	Port        int
	BytesIn     *int64
	BytesOut    *int64
	ErrorReason string // ErrorReason describes why the connection failed, or empty if none.
	ReceivedAt  time.Time
	ConnectedAt *time.Time
	ClosedAt    *time.Time
	Duration    *time.Duration // Duration is the time from receipt to close, or nil if not closed.
}
```
