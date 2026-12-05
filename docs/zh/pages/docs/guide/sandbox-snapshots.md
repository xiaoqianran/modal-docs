<!-- modal-docs: machine-translated zh-CN from English source -->

# 快照

沙箱支持快照，允许您保存沙箱的状态
并稍后恢复。这对于：

* 减少启动延迟
* 创建自定义环境供您的沙箱运行
* 备份沙箱的状态以进行调试
* 以相同的初始状态运行大规模实验
* 分支沙箱的状态以独立测试不同的代码更改

Modal 目前支持三种不同类型的 Sandbox 快照：

1. [文件系统快照](#filesystem-snapshots)
2. [目录快照](#directory-snapshots)
3. [内存快照](#memory-snapshots)

## 快照保留

不同的快照类型有不同的保留策略：

|快照类型|默认保留期限 |
| ------------------- | ------------------------ |
|文件系统快照 |创建后 30 天 |
|目录快照 |创建后 30 天 |
|内存快照|创建后 7 天 |

<Callout variant="warning">
**v1.5 (Python) / v0.8.0 (Go/JS) 中的重大更改：** 文件系统快照现在默认为 30 天 TTL。以前，文件系统快照无限期保留，目录快照已默认为 30 天。 `snapshot_filesystem()` 和 `snapshot_directory()` 现在都接受显式 TTL 参数，您可以使用该参数覆盖默认值，包括选择完全退出过期。

</Callout>

文件系统快照和目录快照是[Images](/docs/sdk/py/latest/Image)，并在其 TTL 过期（默认为 30 天）后自动进行垃圾收集。您可以在创建快照时配置自定义 TTL，或选择完全退出过期状态以无限期保留快照。内存快照在创建后 7 天后过期，目前无法延期。

以下是为每种快照类型配置自定义 TTL 的方法：

<CodeTabs>
  {#snippet python()}

```python notest
# Filesystem snapshot with custom TTL of 7 days
image = sb.snapshot_filesystem(ttl=7 * 24 * 3600)

# Filesystem snapshot with no expiry (retain indefinitely, like the pre-v1.5 default)
image = sb.snapshot_filesystem(ttl=None)

# Directory snapshot with custom TTL of 7 days
snapshot = sb.snapshot_directory("/project", ttl=7 * 24 * 3600)

# Directory snapshot with no expiry
snapshot = sb.snapshot_directory("/project", ttl=None)
```

{/片段}
{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("sandbox-snapshots", {
  createIfMissing: true,
});
const baseImage = modal.images.fromRegistry("python:3.13-slim");
const sb = await modal.sandboxes.create(app, baseImage);
await (await sb.exec(["mkdir", "-p", "/project"])).wait();

// Filesystem snapshot with custom TTL of 7 days
let image = await sb.snapshotFilesystem({ ttlMs: 7 * 24 * 3600 * 1000 });

// Filesystem snapshot with no expiry (retain indefinitely, like the pre-v0.8.0 default)
image = await sb.snapshotFilesystem({ ttlMs: null });

// Directory snapshot with custom TTL of 7 days
let snapshot = await sb.snapshotDirectory("/project", {
  ttlMs: 7 * 24 * 3600 * 1000,
});

// Directory snapshot with no expiry
snapshot = await sb.snapshotDirectory("/project", { ttlMs: null });
await sb.terminate();
```

{/片段}
{#snippet go()}

```go notest
package main

import (
	"context"
	"fmt"
	"time"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()
	app, _ := mc.Apps.FromName(ctx, "sandbox-snapshots", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	baseImage := mc.Images.FromRegistry("python:3.13-slim", nil)
	sb, _ := mc.Sandboxes.Create(ctx, app, baseImage, nil)
	p, _ := sb.Exec(ctx, []string{"mkdir", "-p", "/project"}, nil)
	p.Wait(ctx, nil)

	// Filesystem snapshot with custom TTL of 7 days
	image, _ := sb.SnapshotFilesystem(ctx, &modal.SandboxSnapshotFilesystemParams{
		TTL: 7 * 24 * time.Hour,
	})
	fmt.Println(image.ImageID)

	// Filesystem snapshot with no expiry (retain indefinitely, like the pre-v0.8.0 default)
	image, _ = sb.SnapshotFilesystem(ctx, &modal.SandboxSnapshotFilesystemParams{
		TTL: modal.NoExpiryTTL,
	})
	fmt.Println(image.ImageID)

	// Directory snapshot with custom TTL of 7 days
	snapshot, _ := sb.SnapshotDirectory(ctx, "/project", &modal.SandboxSnapshotDirectoryParams{
		TTL: 7 * 24 * time.Hour,
	})
	fmt.Println(snapshot.ImageID)

	// Directory snapshot with no expiry
	snapshot, _ = sb.SnapshotDirectory(ctx, "/project", &modal.SandboxSnapshotDirectoryParams{
		TTL: modal.NoExpiryTTL,
	})
	fmt.Println(snapshot.ImageID)
	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>
如果您尝试使用过期的快照，Modal 将在将镜像安装到正在运行的沙箱中时立即引发 `NotFoundError`，或者在从过期镜像启动新沙箱时首次交互（例如 `exec` 或 `wait`）。通过 ID 引用图像是惰性的，即使提供的图像 ID 已被删除，也不会在构造时引发错误。

要管理长期快照的存储，您可以在不再需要时以编程方式删除它们。有关详细信息，请参阅[删除快照](#deleting-snapshots)。

## 文件系统快照

文件系统快照是沙箱根文件系统在给定时间点的副本。
这些快照是[图像](/docs/sdk/py/latest/Image)，可用于创建新的沙箱。

拍摄正在运行的 Sandbox 的文件系统的快照，然后从生成的 Image 启动一个新的 Sandbox：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("sandbox-fs-snapshot-test", create_if_missing=True)

sb = modal.Sandbox.create(app=app)
p = sb.exec("bash", "-c", "echo 'test' > /test")
p.wait()
assert p.returncode == 0, "failed to write to file"
image = sb.snapshot_filesystem()
sb.terminate()

sb2 = modal.Sandbox.create(image=image, app=app)
p2 = sb2.exec("bash", "-c", "cat /test")
assert p2.stdout.read().strip() == "test"
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);
const p = await sb.exec(["bash", "-c", "echo 'test' > /test"]);
await p.wait();
const snapshotImage = await sb.snapshotFilesystem();
await sb.terminate();

const sb2 = await modal.sandboxes.create(app, snapshotImage);
const p2 = await sb2.exec(["bash", "-c", "cat /test"], { stdout: "pipe" });
console.assert((await p2.stdout.readText()).trim() === "test");
await sb2.terminate();
```

{/片段}

{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)
p, _ := sb.Exec(ctx, []string{"bash", "-c", "echo 'test' > /test"}, nil)
p.Wait(ctx, nil)
snapshotImage, _ := sb.SnapshotFilesystem(ctx, nil)
sb.Terminate(ctx, nil)

sb2, _ := mc.Sandboxes.Create(ctx, app, snapshotImage, nil)
p2, _ := sb2.Exec(ctx, []string{"bash", "-c", "cat /test"}, &modal.SandboxExecParams{
	Stdout: modal.Pipe,
})
stdout, _ := io.ReadAll(p2.Stdout)
fmt.Println(strings.TrimSpace(string(stdout)))
sb2.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

文件系统快照针对性能进行了优化：它们被计算为差异
来自您的基础映像，因此仅存储修改后的文件。恢复文件系统快照
利用与我们为沙盒快速冷启动相同的基础设施。

请参阅[快照保留](#snapshot-retention)了解 TTL 配置选项，并参阅[删除快照](#deleting-snapshots)了解如何管理快照存储。

请注意，文件系统快照仅涵盖沙盒的根文件系统。
此快照不涵盖任何已安装的[卷](/docs/guide/volumes)
并且不会包含在生成的图像中。

### 分叉

由于文件系统快照是[图像](/docs/sdk/py/latest/modal.Image)，因此您可以从同一快照创建多个沙箱。每个沙盒都以快照文件系统的相同副本开始，因此您可以使用它来运行并行工作负载或独立测试不同的更改。

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("sandbox-fork-example", create_if_missing=True)

sb = modal.Sandbox.create(app=app)
p = sb.exec("bash", "-c", "pip install numpy && echo 'setup done' > /status")
p.wait()

image = sb.snapshot_filesystem()
sb.terminate()

# Start multiple Sandboxes from the same snapshot
sb2 = modal.Sandbox.create(image=image, app=app)
sb3 = modal.Sandbox.create(image=image, app=app)

# Each fork starts from the snapshotted state
assert sb2.exec("cat", "/status").stdout.read().strip() == "setup done"
assert sb3.exec("cat", "/status").stdout.read().strip() == "setup done"
```

{/片段}
{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);
const p = await sb.exec([
  "bash",
  "-c",
  "pip install numpy && echo 'setup done' > /status",
]);
await p.wait();

const snapshot = await sb.snapshotFilesystem();
await sb.terminate();

// Start multiple Sandboxes from the same snapshot
const sb2 = await modal.sandboxes.create(app, snapshot);
const sb3 = await modal.sandboxes.create(app, snapshot);

// Each fork starts from the snapshotted state
const p2 = await sb2.exec(["cat", "/status"]);
console.assert((await p2.stdout.readText()).trim() === "setup done");
const p3 = await sb3.exec(["cat", "/status"]);
console.assert((await p3.stdout.readText()).trim() === "setup done");
```

{/片段}
{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)
p, _ := sb.Exec(ctx, []string{"bash", "-c", "pip install numpy && echo 'setup done' > /status"}, nil)
p.Wait(ctx, nil)

snapshot, _ := sb.SnapshotFilesystem(ctx, nil)
sb.Terminate(ctx, nil)

// Start multiple Sandboxes from the same snapshot
sb2, _ := mc.Sandboxes.Create(ctx, app, snapshot, nil)
sb3, _ := mc.Sandboxes.Create(ctx, app, snapshot, nil)

// Each fork starts from the snapshotted state
p2, _ := sb2.Exec(ctx, []string{"cat", "/status"}, nil)
stdout2, _ := io.ReadAll(p2.Stdout)
fmt.Println(strings.TrimSpace(string(stdout2))) // "setup done"

p3, _ := sb3.Exec(ctx, []string{"cat", "/status"}, nil)
stdout3, _ := io.ReadAll(p3.Stdout)
fmt.Println(strings.TrimSpace(string(stdout3))) // "setup done"
```

{/片段} </CodeTabs>

## 目录快照

目录快照允许您对正在运行的沙箱中的特定目录进行快照。生成的快照是一个图像，然后可以将其安装到另一个已经运行的沙箱中（通常在稍后的时间），这可用于：
* **独立于应用程序代码更新系统依赖项**：可以通过从更新的基础映像启动新的沙箱，然后安装到之前快照的应用程序代码中来更新基础依赖项。
* **将热池与快照结合使用**：对于受益于沙盒的[热池](/docs/examples/sandbox_pool) 来减少启动延迟的用例，第一次初始化现在可以在热池中进行，而不会失去在以后某个时间点恢复特定于应用程序的代码的能力。
* **加快先前会话的恢复速度**：当容器加载文件时，已安装映像中的文件会被优先考虑，因此与从完整文件系统映像启动相比，安装目录可以加快沙盒恢复速度。

### 用法

使用`snapshot_directory`对目录进行快照，
`mount_image` 在目录路径上挂载先前的目录快照，
和 `unmount_image` 稍后删除已安装的图像。
要使用客户持有的密钥材料保护目录快照，请参阅
[客户提供的加密密钥](/docs/guide/customer-supplied-encryption-keys#directory-snapshots)。

<CodeTabs>
  {#snippet python()}

```python notest
sb = modal.Sandbox.create(app=app)
# Write some dummy data
sb.exec("bash", "-c", "mkdir /project && echo 'data' > /project/file.txt").wait()

# Snapshot the directory
snapshot = sb.snapshot_directory("/project")

# Ok to throw away the old Sandbox at this point
sb.terminate()

# Mount the snapshot in a new Sandbox
sb2 = modal.Sandbox.create(app=app)
try:
    sb2.mount_image("/project", snapshot)
except modal.exception.NotFoundError:
    # Handle a potential ttl expiry of the old snapshot here
    ...

# The Sandbox now has access to the previous project state
assert sb2.exec("cat", "/project/file.txt").stdout.read().strip() == "data"

```

{/片段}
{#snippet javascript()}

```javascript notest
import { NotFoundError } from "modal";

const sb = await modal.sandboxes.create(app, image);
// Write some dummy data
const p = await sb.exec([
  "bash",
  "-c",
  "mkdir /project && echo 'data' > /project/file.txt",
]);
await p.wait();

// Snapshot the directory
const snapshot = await sb.snapshotDirectory("/project");

// Ok to throw away the old Sandbox at this point
await sb.terminate();

// Mount the snapshot in a new Sandbox
const sb2 = await modal.sandboxes.create(app, image);
try {
  await sb2.mountImage("/project", snapshot);
} catch (e) {
  if (e instanceof NotFoundError) {
    // Handle a potential ttl expiry of the old snapshot here
  }
}

// The Sandbox now has access to the previous project state
const p2 = await sb2.exec(["cat", "/project/file.txt"]);
console.assert((await p2.stdout.readText()).trim() === "data");
```

{/片段}
{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)

// Write some dummy data
p, _ := sb.Exec(ctx, []string{"bash", "-c", "mkdir /project && echo 'data' > /project/file.txt"}, nil)
p.Wait(ctx, nil)

// Snapshot the directory
snapshot, _ := sb.SnapshotDirectory(ctx, "/project", nil)

// Ok to throw away the old Sandbox at this point
sb.Terminate(ctx, nil)

// Mount the snapshot in a new Sandbox
sb2, _ := mc.Sandboxes.Create(ctx, app, image, nil)

if err := sb2.MountImage(ctx, "/project", snapshot, nil); err != nil {
  var notFound modal.NotFoundError
  if errors.As(err, &notFound) {
    // Handle a potential ttl expiry of the old snapshot here
  }
}

// The Sandbox now has access to the previous project state
p2, _ := sb2.Exec(ctx, []string{"cat", "/project/file.txt"}, nil)
stdout, _ := io.ReadAll(p2.Stdout)
fmt.Println(strings.TrimSpace(string(stdout))) // "data"
```
{/片段} </CodeTabs>

### 卸载已安装的映像

要卸载以前安装的映像，
在您传递到 `mount_image` 的确切路径上调用 `unmount_image`。
卸载后，该路径下的底层沙箱文件系统再次可见。

<CodeTabs>
  {#snippet python()}

```python notest
sb2.unmount_image("/project")
```

{/片段}
{#snippet javascript()}

```javascript notest
await sb2.unmountImage("/project");
```

{/片段}
{#snippet go()}

```go notest
_ = sb2.UnmountImage(ctx, "/project", nil)
```

{/片段} </CodeTabs>

## 内存快照

<Callout variant="alpha">

目前存在许多已知的[限制](#limitations)。

</Callout>沙箱内存快照是沙箱整个状态的副本，包括内存中和文件系统上的状态。稍后可以恢复这些快照以创建新的沙箱，它是原始沙箱的精确克隆。

两个 [运行时](/docs/guide/runtime-and-platform#runtime) 都支持内存快照，我们建议将内存快照与 `runtime="vm"` 结合使用。

要拍摄内存快照，请创建一个启用内存快照的沙盒，然后调用其实验性快照方法，该方法返回一个`SandboxSnapshot`：

<CodeTabs>
  {#snippet python()}

```python notest
app = modal.App.lookup("sandbox-snapshot", create_if_missing=True)

# The named Image was built and published ahead of time with `curl` and `procps`
# installed, which the checks below rely on:
#
#     modal.Image.debian_slim().apt_install("curl", "procps").build(app).publish("sandbox-snapshot-base")

sb = modal.Sandbox.create(
    "python3", "-m", "http.server", "8000",
    app=app,
    # prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
    image=modal.Image.from_name("sandbox-snapshot-base"),
    runtime="vm",
    _experimental_enable_snapshot=True,
)

print(f"Performing snapshot of {sb.object_id} ...")
snapshot = sb._experimental_snapshot()
```

{/片段}

{#snippet javascript()}

```javascript notest
const snapshotImage = modal.images
  .fromRegistry("python:3.13-slim")
  .dockerfileCommands(["RUN apt-get update && apt-get install -y curl procps"]);

const sb = await modal.sandboxes.create(app, snapshotImage, {
  command: ["python3", "-m", "http.server", "8000"],
  runtime: "vm",
  experimentalEnableSnapshot: true,
});
console.log(`Performing snapshot of ${sb.sandboxId} ...`);
const snapshot = await sb.experimentalSnapshot();
```

{/片段}

{#snippet go()}

```go notest
snapshotImage := mc.Images.FromRegistry("python:3.13-slim", nil).DockerfileCommands([]string{
	"RUN apt-get update && apt-get install -y curl procps",
}, nil)

sb, _ := mc.Sandboxes.Create(ctx, app, snapshotImage, &modal.SandboxCreateParams{
	Command:                    []string{"python3", "-m", "http.server", "8000"},
	Runtime:                    modal.SandboxRuntimeVM,
	ExperimentalEnableSnapshot: true,
})
fmt.Printf("Performing snapshot of %s ...\n", sb.SandboxID)
snapshot, _ := sb.ExperimentalSnapshot(ctx, nil)
fmt.Printf("Snapshot ID: %s\n", snapshot.SnapshotID)
```

{/片段} </CodeTabs>

从返回的`SandboxSnapshot`创建一个新的沙箱：

<CodeTabs>
  {#snippet python()}

```python notest
print(f"Restoring from snapshot {sb.object_id} ...")
sb2 = modal.Sandbox._experimental_from_snapshot(snapshot)

print("Let's see that the http.server is still running...")
p = sb2.exec("ps", "aux")
print(p.stdout.read())

# Talk to snapshotted Sandbox http.server
p = sb2.exec("curl", "http://localhost:8000/")
reply = p.stdout.read()
print(reply)  # <!DOCTYPE HTML><html lang...
```

{/片段}
{#snippet javascript()}

```javascript notest
console.log(`Restoring from snapshot ${snapshot.snapshotId} ...`);
const sb2 = await modal.sandboxes.experimentalFromSnapshot(snapshot);

console.log("Let's see that the http.server is still running...");
let p = await sb2.exec(["ps", "aux"], { stdout: "pipe" });
console.log(await p.stdout.readText());

// Talk to snapshotted Sandbox http.server
p = await sb2.exec(["curl", "http://localhost:8000/"], { stdout: "pipe" });
console.log(await p.stdout.readText());
await sb2.terminate();
```

{/片段}

{#snippet go()}

```go notest
fmt.Printf("Restoring from snapshot %s ...\n", snapshot.SnapshotID)
sb2, _ := mc.Sandboxes.ExperimentalFromSnapshot(ctx, snapshot, nil)

fmt.Println("Let's see that the http.server is still running...")
p, _ := sb2.Exec(ctx, []string{"ps", "aux"}, &modal.SandboxExecParams{
	Stdout: modal.Pipe,
})
stdout, _ := io.ReadAll(p.Stdout)
fmt.Print(string(stdout))

// Talk to snapshotted Sandbox http.server
p, _ = sb2.Exec(ctx, []string{"curl", "http://localhost:8000/"}, &modal.SandboxExecParams{
	Stdout: modal.Pipe,
})
stdout, _ = io.ReadAll(p.Stdout)
fmt.Print(string(stdout))
sb2.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

新沙箱将是原始沙箱的副本。所有正在运行的进程仍将运行，处于与快照时相同的状态，并且对文件系统所做的任何更改都将可见。

要稍后从快照恢复，请保存其 ID。然后通过该 ID 查找快照并从中恢复：

<CodeTabs>
  {#snippet python()}

```python notest
snapshot_id = snapshot.object_id
# ... save the Sandbox ID (sb-123abc) for later
# sometime in the future...
snapshot = modal.SandboxSnapshot.from_id(snapshot_id)
sandbox = modal.Sandbox._experimental_from_snapshot(snapshot)
```

{/片段}

{#snippet javascript()}

```javascript notest
const snapshotId = snapshot.snapshotId;
// ... save the snapshot ID for later
// sometime in the future...
const savedSnapshot = await modal.sandboxSnapshots.fromId(snapshotId);
const sandbox = await modal.sandboxes.experimentalFromSnapshot(savedSnapshot);
```

{/片段}

{#snippet go()}

```go notest
snapshotID := snapshot.SnapshotID
// ... save the snapshot ID for later
// sometime in the future...
savedSnapshot, _ := mc.SandboxSnapshots.FromID(ctx, snapshotID, nil)
sandbox, _ := mc.Sandboxes.ExperimentalFromSnapshot(ctx, savedSnapshot, nil)
```

{/片段} </CodeTabs>请注意，这些方法是*实验性的*，我们将来可能会更改它们。

### 重新快照

当从“本身”从内存快照创建的沙箱创建新的内存快照时，新快照将继承原始快照的到期日期。
这意味着快照状态的“链”只能变得与该系列中第一个快照的到期日期一样旧。

例如，以下示例中的快照\_2在创建后仅在3天内有效：

<CodeTabs>
  {#snippet python()}

```python notest
sandbox_1 = modal.Sandbox.create(runtime="vm", _experimental_enable_snapshot=True)

# snapshot_1 has a lifetime of 7 days from creation
snapshot_1 = sandbox_1._experimental_snapshot()

# 4 days later we do a restore + snapshot from snapshot_1
print(f"Restoring from snapshot {snapshot_1.object_id} ...")
sandbox_2 = modal.Sandbox._experimental_from_snapshot(snapshot_1)
snapshot_2 = sandbox_2._experimental_snapshot()
# snapshot_2 now has a lifetime of 7 - 4 = 3 days from creation
```

{/片段}

{#snippet javascript()}

```javascript notest
const sandbox1 = await modal.sandboxes.create(app, image, {
  runtime: "vm",
  experimentalEnableSnapshot: true,
});
// snapshot1 has a lifetime of 7 days from creation
const snapshot1 = await sandbox1.experimentalSnapshot();

// 4 days later, restore and snapshot again
console.log(`Restoring from snapshot ${snapshot1.snapshotId} ...`);
const sandbox2 = await modal.sandboxes.experimentalFromSnapshot(snapshot1);
const snapshot2 = await sandbox2.experimentalSnapshot();
// The new snapshot now has a lifetime of 7 - 4 = 3 days from creation
```

{/片段}

{#snippet go()}

```go notest
sandbox1, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Runtime:                    modal.SandboxRuntimeVM,
	ExperimentalEnableSnapshot: true,
})
// snapshot1 has a lifetime of 7 days from creation
snapshot1, _ := sandbox1.ExperimentalSnapshot(ctx, nil)

// 4 days later, restore and snapshot again
fmt.Printf("Restoring from snapshot %s ...\n", snapshot1.SnapshotID)
sandbox2, _ := mc.Sandboxes.ExperimentalFromSnapshot(ctx, snapshot1, nil)
snapshot2, _ := sandbox2.ExperimentalSnapshot(ctx, nil)
// snapshot2 now has a lifetime of 7 - 4 = 3 days from creation
```

{/片段} </CodeTabs>

### 限制
* 沙箱内存快照在创建后 7 天后过期（请参阅[快照保留](#snapshot-retention)）。对于更持久的快照，请尝试[文件系统快照](#filesystem-snapshots)。
* 拍摄快照时，打开的 TCP 连接将自动关闭，并且在恢复快照时需要重新打开。
* 对沙盒进行快照目前将导致其终止。我们打算尽快取消此限制。
* 在启用内存快照或从快照恢复的情况下创建的沙箱无法与 GPU 一起运行。
* 当 exec 命令仍在运行时，无法对沙盒进行快照。此外，由 exec 调用启动的任何后台进程在快照后都不会正确恢复。
* 启用内存快照创建的 Sandbox 只能在与原始 Sandbox 运行时完全相同的实例类型上进行恢复。鉴于莫代尔的运力多样化，这有时会导致调度延迟。
* 启用内存快照创建的沙箱无法固定其区域，并且从内存快照恢复的沙箱会安排在原始实例类型可用的任何位置。

## 退出快照

<Callout variant="beta">
退出快照不能保证沙盒的文件系统在罕见的硬件故障的情况下得以保留。如果您需要更强的持久性保证，请考虑使用 [Volumes](/docs/guide/volumes)。

</Callout>

退出快照拍摄[文件系统快照](#filesystem-snapshots)
在正常和不正常的沙箱退出时自动执行，包括
`terminate()`、入口点完成、空闲超时、生命周期到期和 OOM。

当您在沙箱消失后想要文件系统状态时，这非常有用
必须首先自己对文件系统进行快照。典型用途：

* 在空闲超时后恢复代理或编码会话
* 从意外退出的沙盒中恢复工作
* 避免您自己的拆解和飞行中的手动快照之间的竞争

### 用法

通过在创建时设置 `enable_exit_snapshot` 来选择加入
实验选项，然后获取结果[图像](/docs/guide/images)
沙箱退出后：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("exit-snapshot-example", create_if_missing=True)

sb = modal.Sandbox.create(
    "bash",
    "-c",
    "echo hello > /tmp/marker.txt",
    app=app,
    experimental_options={"enable_exit_snapshot": True},
)
sb.wait()

image = sb._experimental_get_exit_snapshot()
restored = modal.Sandbox.create(app=app, image=image)
print(restored.filesystem.read_text("/tmp/marker.txt"))  # "hello\n"
restored.terminate()
```

{/片段}
{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("exit-snapshot-example", {
  createIfMissing: true,
});
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image, {
  command: ["bash", "-c", "echo hello > /tmp/marker.txt"],
  experimentalOptions: { enable_exit_snapshot: true },
});
await sb.wait();

const snapshot = await sb.experimentalGetExitSnapshot();
const restored = await modal.sandboxes.create(app, snapshot);
console.log(await restored.filesystem.readText("/tmp/marker.txt")); // "hello"
await restored.terminate();
```

{/片段}
{#snippet go()}

```go notest
package main

import (
	"context"
	"fmt"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()

	app, _ := mc.Apps.FromName(ctx, "exit-snapshot-example", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)

	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		Command:             []string{"bash", "-c", "echo hello > /tmp/marker.txt"},
		ExperimentalOptions: map[string]any{"enable_exit_snapshot": true},
	})
	sb.Wait(ctx, nil)

	snapshot, _ := sb.ExperimentalGetExitSnapshot(ctx, nil)
	restored, _ := mc.Sandboxes.Create(ctx, app, snapshot, nil)
	text, _ := restored.Filesystem.ReadText(ctx, "/tmp/marker.txt", nil)
	fmt.Println(text) // "hello"
	restored.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

您还可以稍后通过 ID 重新连接到沙盒并获取退出快照
从那个手柄。当创建和恢复发生在
不同的流程：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("exit-snapshot-example", create_if_missing=True)

# Process A: create a Sandbox, do work, then let it idle out or terminate.
sb = modal.Sandbox.create(
    app=app,
    experimental_options={"enable_exit_snapshot": True},
)
sb.filesystem.write_text("session state", "/workspace/state.txt")
sandbox_id = sb.object_id
sb.terminate(wait=True)

# Process B: resume from the exit snapshot.
sb = modal.Sandbox.from_id(sandbox_id)
image = sb._experimental_get_exit_snapshot()
sb2 = modal.Sandbox.create(app=app, image=image)
print(sb2.filesystem.read_text("/workspace/state.txt"))  # "session state"
sb2.terminate()
```

{/片段}
{#snippet javascript()}

```javascript notest
// Process A: create a Sandbox, do work, then let it idle out or terminate.
const sb = await modal.sandboxes.create(app, image, {
  experimentalOptions: { enable_exit_snapshot: true },
});
await sb.filesystem.writeText("session state", "/workspace/state.txt");
const sandboxId = sb.sandboxId;
await sb.terminate({ wait: true });

// Process B: resume from the exit snapshot.
const sb1 = await modal.sandboxes.fromId(sandboxId);
const snapshot = await sb1.experimentalGetExitSnapshot();
const sb2 = await modal.sandboxes.create(app, snapshot);
console.log(await sb2.filesystem.readText("/workspace/state.txt")); // "session state"
await sb2.terminate();
```

{/片段}
{#snippet go()}

```go notest
// Process A: create a Sandbox, do work, then let it idle out or terminate.
sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	ExperimentalOptions: map[string]any{"enable_exit_snapshot": true},
})
sb.Filesystem.WriteText(ctx, "session state", "/workspace/state.txt", nil)
sandboxID := sb.SandboxID
sb.Terminate(ctx, &modal.SandboxTerminateParams{Wait: true})

// Process B: resume from the exit snapshot.
sb, _ = mc.Sandboxes.FromID(ctx, sandboxID, nil)
snapshot, _ := sb.ExperimentalGetExitSnapshot(ctx, nil)
sb2, _ := mc.Sandboxes.Create(ctx, app, snapshot, nil)
text, _ := sb2.Filesystem.ReadText(ctx, "/workspace/state.txt", nil)
fmt.Println(text) // "session state"
sb2.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

### 等待快照

获取退出快照长轮询，直到快照到达终端
状态。 timeout 参数控制等待的时间：

|超时 |行为 |
| ---------------- | ---------------------------------------------------------------- ||取消设置（默认）|等待快照成功或失败 |
| `0` |立即检查；如果待处理，则会失败并显示 `TimeoutError` |
| `> 0` |等待指定的持续时间 |

成功时，该方法会返回一个 `Image`，您可以使用它来创建新的
沙盒。

### 错误

获取退出快照可能会失败并出现以下错误：

|错误 |当 |
| ------------------------ | -------------------------------------------------------------------------------------------------- |
| `SnapshotCreationError` |快照创建失败 |
| `TimeoutError` |超时后仍待处理 |
| `InvalidError` |沙盒上未启用退出快照，或超时为负数 |
| `NotFoundError` |沙盒不再存在 |

在 Python 中，这些都是 `modal.exception` 类。请注意，`TimeoutError` 是
Modal 自己的类而不是 Python 的内置类，所以一个裸露的 `except TimeoutError`
不会抓住它。

＃＃＃ 保留退出快照 图像在创建后保留 30 天，与
默认为[文件系统快照](#snapshot-retention)。
之后，尝试使用该图像失败，并显示 `NotFoundError`。

### 限制

* **仅限文件系统。** 退出快照捕获沙箱文件系统，而不是
  内存或目录挂载。
* **仅限主容器。** [Sidecar 容器](/docs/guide/sandbox-sidecars)
  不包括在内。
* **每个快照最大 256 GiB 的已更改文件数据。** 此限制适用于
  快照需要处理的文件的总大小。
* **不包括抢占。** GPU 沙箱 [可能在抢占式上运行
容量](/docs/guide/sandbox-resources#gpu-sandboxes)，以及抢占的
  主机通常不会给沙盒足够的时间来退出
  快照。这仅影响 GPU 沙箱 - CPU 沙箱不受影响
  可抢占。如果您依赖 GPU 沙箱的退出快照，也
  [文件系统快照](#filesystem-snapshots)
  定期。
* **快照失败会丢失沙盒的文件系统状态。** 如果您需要
  定期持久化具有更强的持久性保证的状态，更喜欢
  [卷](/docs/guide/volumes)。

## 保持沙箱状态

要在沙箱会话中保留状态，您需要：

1. **触发快照。** 快照是从沙箱外部触发的，通常是在终止之前。一种常见的模式是在沙箱内运行 exec 进程并等待其退出。一旦完成，控制器就会拍摄快照并终止沙箱。
2. **存储快照 ID。** 您需要此 ID 以便稍后从快照恢复。它通常由会话或用户 ID 进行键控，并且可以存储在数据库、外部键值存储或 [Modal Dict](/docs/guide/dicts) 中。
以下示例展示了这种模式。此代码通常会在模态函数或您自己的后端中运行，编排沙箱：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("sandbox-snapshot-lifecycle", create_if_missing=True)
snapshot_store = modal.Dict.from_name("sandbox-snapshots", create_if_missing=True)
session_id = "sess_a1b2c3d4"

# Restore from snapshot, or use the base image
if session_id in snapshot_store:
    image = modal.Image.from_id(snapshot_store[session_id])
else:
    # prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
    image = modal.Image.from_name("sandbox-session-base")

sb = modal.Sandbox.create(image=image, app=app)

# Run agent which exits when ready to be snapshotted
p = sb.exec("python", "agent.py")
p.wait()

# Snapshot and store the object_id
snapshot_store[session_id] = sb.snapshot_filesystem().object_id
sb.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
// Replace this in-process map with your database or key-value store.
const snapshotStore = new Map();
const sessionId = "sess_a1b2c3d4";

// Restore from snapshot, or use the base Image.
let restoredImage = image;
const snapshotId = snapshotStore.get(sessionId);
if (snapshotId) {
  restoredImage = await modal.images.fromId(snapshotId);
}

const sb = await modal.sandboxes.create(app, restoredImage);

// Run agent which exits when ready to be snapshotted.
const p = await sb.exec(["python", "agent.py"]);
await p.wait();

// Snapshot and store the Image ID.
const snapshot = await sb.snapshotFilesystem();
snapshotStore.set(sessionId, snapshot.imageId);
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
// Replace this in-process map with your database or key-value store.
snapshotStore := map[string]string{}
sessionID := "sess_a1b2c3d4"

// Restore from snapshot, or use the base Image.
restoredImage := image
if snapshotID, ok := snapshotStore[sessionID]; ok {
	restoredImage, _ = mc.Images.FromID(ctx, snapshotID, nil)
}

sb, _ := mc.Sandboxes.Create(ctx, app, restoredImage, nil)

// Run agent which exits when ready to be snapshotted.
p, _ := sb.Exec(ctx, []string{"python", "agent.py"}, nil)
p.Wait(ctx, nil)

// Snapshot and store the Image ID.
snapshot, _ := sb.SnapshotFilesystem(ctx, nil)
snapshotStore[sessionID] = snapshot.ImageID
sb.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

## 删除快照

由于文件系统和目录快照都是[图像](/docs/sdk/py/latest/Image)，因此您可以使用图像删除 API 删除它们。这对于管理存储或遵守数据保留策略很有用。

<Callout variant="warning">

删除是不可逆的。已删除的快照无法恢复，并且配置为使用已删除快照的任何沙盒都将无法启动。

</Callout>

<CodeTabs>
  {#snippet python()}

```python notest
import modal.experimental

# Get the image ID from a filesystem or directory snapshot
image = sb.snapshot_filesystem()
# or: image = sb.snapshot_directory("/project")
image_id = image.object_id  # e.g., "im-abc123"

# Later, delete the snapshot when no longer needed
modal.experimental.image_delete(image_id)
```

{/片段}
{#snippet javascript()}

```javascript notest
// Get the image ID from a filesystem or directory snapshot
const image = await sb.snapshotFilesystem();
// or: const image = await sb.snapshotDirectory("/project");
const imageId = image.imageId; // e.g., "im-abc123"

// Later, delete the snapshot when no longer needed
await modal.images.delete(imageId);
```

{/片段}
{#snippet go()}

```go notest
// Get the image ID from a filesystem or directory snapshot
snapshotImage, _ := sb.SnapshotFilesystem(ctx, nil)
// or: snapshotImage, _ := sb.SnapshotDirectory(ctx, "/project", nil)
imageId := snapshotImage.ImageID // e.g., "im-abc123"

// Later, delete the snapshot when no longer needed
mc.Images.Delete(ctx, imageId, nil)
```

{/片段} </CodeTabs>

要删除快照，您需要自己跟踪图像 ID（例如，在数据库或 [Modal Dict](/docs/guide/dicts) 中），因为目前没有 API 可以列出您创建的所有快照。