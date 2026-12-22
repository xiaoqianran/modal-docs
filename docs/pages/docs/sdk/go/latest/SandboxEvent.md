# SandboxEvent

SandboxEvent is exec, TCP, or HTTP activity recorded by a Sandbox.
Byte counts are nil if unavailable or too large to fit in an int64.

```go
type SandboxEvent interface {
	isSandboxEvent()
}
```
