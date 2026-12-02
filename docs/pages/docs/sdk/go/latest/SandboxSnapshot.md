# SandboxSnapshot

SandboxSnapshot is a stored Sandbox memory snapshot created by calling
ExperimentalSnapshot on a Sandbox instance. This includes both the filesystem
and memory state of the original Sandbox at the time the snapshot was taken.

```go
type SandboxSnapshot struct {
	SnapshotID string
}
```

## FromID

*Accessed via `client.SandboxSnapshots`*

```go
FromID(ctx context.Context, snapshotID string, params *SandboxSnapshotFromIDParams) (*SandboxSnapshot, error)
```

FromID constructs a SandboxSnapshot for an existing snapshot ID.

**Parameters** (`SandboxSnapshotFromIDParams`)

SandboxSnapshotFromIDParams are options for SandboxSnapshotService.FromID.

*No configurable options.*

## ExperimentalDelete

*Accessed via `client.SandboxSnapshots`*

```go
ExperimentalDelete(ctx context.Context, snapshotID string, params *SandboxSnapshotExperimentalDeleteParams) error
```

ExperimentalDelete permanently deletes a Sandbox memory snapshot by ID.

The snapshot's contents become unrecoverable, and Sandboxes can no longer be
restored from it. Deleting a snapshot that is still being uploaded returns an
error.

EXPERIMENTAL: the API is subject to change.

**Parameters** (`SandboxSnapshotExperimentalDeleteParams`)

SandboxSnapshotExperimentalDeleteParams are options for SandboxSnapshotService.ExperimentalDelete.

*No configurable options.*
