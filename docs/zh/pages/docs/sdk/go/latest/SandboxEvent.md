<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒事件

SandboxEvent 是 Sandbox 记录的 exec、TCP 或 HTTP 活动。
如果字节计数不可用或太大而无法容纳 int64，则字节计数为零。

```go
type SandboxEvent interface {
	isSandboxEvent()
}
```