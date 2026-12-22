<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒HTTPEvent

SandboxHTTPEvent 是 Sandbox 收到的 HTTP 请求。路径不包括
查询字符串。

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