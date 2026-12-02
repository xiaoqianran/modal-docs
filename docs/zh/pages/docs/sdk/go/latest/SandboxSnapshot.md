<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱快照

SandboxSnapshot是通过调用创建的存储Sandbox内存快照
沙盒实例上的实验快照。这包括文件系统
以及拍摄快照时原始沙箱的内存状态。

```go
type SandboxSnapshot struct {
	SnapshotID string
}
```

## 来自ID

*通过`client.SandboxSnapshots`访问*

```go
FromID(ctx context.Context, snapshotID string, params *SandboxSnapshotFromIDParams) (*SandboxSnapshot, error)
```

FromID 为现有快照 ID 构造 SandboxSnapshot。

**参数** (`SandboxSnapshotFromIDParams`)

SandboxSnapshotFromIDParams 是 SandboxSnapshotService.FromID 的选项。

*没有可配置选项。*

## 实验删除

*通过`client.SandboxSnapshots`访问*

```go
ExperimentalDelete(ctx context.Context, snapshotID string, params *SandboxSnapshotExperimentalDeleteParams) error
```

ExperimentalDelete 根据 ID 永久删除 Sandbox 内存快照。

快照的内容变得不可恢复，并且沙箱不再能够
从中恢复。删除仍在上传的快照会返回
错误。

实验性：API 可能会发生变化。

**参数** (`SandboxSnapshotExperimentalDeleteParams`)

SandboxSnapshotExperimentalDeleteParams 是 SandboxSnapshotService.ExperimentalDelete 的选项。

*没有可配置选项。*