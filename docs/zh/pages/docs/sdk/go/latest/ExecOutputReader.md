<!-- modal-docs: machine-translated zh-CN from English source -->

# 执行输出读取器

ExecOutputReader 读取使用 Pipe 配置的 exec stdout 或 stderr，并支持字节检查点。

```go
type ExecOutputReader interface {
	io.ReadCloser
	// Seek moves to a byte offset. You can seek after the stream has ended or
	// been closed, but reading after that seek returns [InvalidError].
	// Do not seek while a read is in progress.
	Seek(offset int64) error //nolint:govet // Exec checkpoints use absolute offsets only.
	// Tell returns the current byte position.
	Tell() int64
}
```