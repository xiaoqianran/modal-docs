# ExecOutputReader

ExecOutputReader reads exec stdout or stderr configured with Pipe and supports byte checkpoints.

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
