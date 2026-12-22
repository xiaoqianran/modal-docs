# SandboxHTTPEvent

SandboxHTTPEvent is an HTTP request received by a Sandbox. Path excludes the
query string.

```go
type SandboxHTTPEvent struct {
	Type        SandboxEventType
	Method      string
	Path        string
	StatusCode  *int
	SourceIP    string // SourceIP is the client's IP address, or empty if unavailable.
	Port        int
	BytesIn     *int64
	BytesOut    *int64
	ReceivedAt  time.Time
	ConnectedAt *time.Time
	UpgradedAt  *time.Time
	FinishedAt  *time.Time
	Duration    *time.Duration // Duration is the time from receipt to finish, or nil if not finished.
	WebSocket   bool
}
```
