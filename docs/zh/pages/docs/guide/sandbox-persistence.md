<!-- modal-docs: machine-translated zh-CN from English source -->

# 坚持

默认情况下，沙箱是短暂的（单会话），但可以选择持久性以跨多个会话暂停和恢复。

临时沙箱不会保留内存或文件系统状态。当它们终止时，它们的状态将被丢弃。这可实现高并发性、高可用性和低成本，并且是数据保留的尊重隐私的默认设置。但许多强化学习部署和代理应用程序需要状态来超越单个会话，例如在长期运行但大多不活动的沙箱中。 Modal 提供了几种持久化的方法：

|产品 |状态持续 |关键用例 |
| ----------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------- |
|持久沙箱 |身份、文件系统、配置 |后台特工|
|文件系统快照（包括退出和目录类型）|文件系统 |后台代理、CI/CD |
|内存快照 |内存、文件系统、配置 |计算机使用、冷启动优化、RL 推出抢占。 |
|卷 |文件系统 |集中座席数据管理 || [CloudBucketMount](/docs/guide/cloud-bucket-mounts#cloud-bucket-mounts) |文件系统 |数据驻留；模态之外的备份。                         |
|文件系统 API |文件系统 |运行时轻量级文件提取 |

## 何时使用持久沙箱

持久沙箱提供了一种抽象，允许用户长时间（≥1 天）并跨越许多暂停/恢复边界与沙箱进行交互。持久沙箱非常适合云代理、后台代理、预览服务器和开发盒。
临时沙箱非常适合 [CI/CD](/docs/examples/ci-on-modal)、评估、RL 部署和计算机使用。对于这些应用程序，一致的沙箱身份和暂停/恢复是不必要的，并且用例受益于临时沙箱的更快调度和更高并发性。

有关采用和操作持久性沙箱的指南，请参阅[持久性沙箱](#persistent-sandboxes)。

## 沙箱和文件系统快照持久性

文件系统快照是沙箱持久性的主力。 Modal 允许用户对 rootfs、rootfs 子目录和 [sidecars](/docs/guide/sandbox-sidecars#sandbox-sidecars) 进行快照。

快照可以在沙箱的生命周期内创建保存点，并通过在[沙箱退出](/docs/guide/sandbox-snapshots#exit-snapshots)上进行快照，在多个临时沙箱之间维持一致的、长期运行的代理会话。
文件系统快照是增量的，支持创建和恢复的高并发性（有关数字，请参阅我们的[沙盒规模](/docs/guide/sandbox-scale) 指南）。一个小的差异，比如源代码编辑，可以在几毫秒内生成快照，并在团队和企业计划上“每秒”在数百个新沙箱中进行分叉。

文件系统快照生成标准的[图像](/docs/guide/images#images)，因此它们可以与 Modal 的图像构建 API 互操作。

为了方便地访问文件系统快照的持久性，请查看使用[**持久沙箱**](#persistent-sandboxes)。通过持久沙箱 API 在几毫秒内暂停和恢复的后台代理正在幕后使用文件系统快照。

## 沙箱和内存快照持久化

沙箱内存快照保存沙箱的完整执行状态：正在运行的进程、内存内容以及内核和用户空间内存中加载的所有内容（请注意，拍摄快照时，打开的 TCP 连接将关闭）。
内存快照持久性的一个关键用例是沙盒就绪恢复时间。在解决计算机使用问题时，启动后恢复 Windows 桌面应用程序状态通常成本高昂（>1 分钟延迟）。

任何难以仅从磁盘状态快速恢复的沙盒应用程序都可以从内存快照中受益。

内存快照还有助于 RL 部署管理。通过对所有沙箱程序状态进行快照，可以[在没有命令日志重播的情况下恢复](https://arxiv.org/pdf/2609.22978)推出会话，并且轨迹可以避免程序状态丢失的偏差。

有关使用详细信息，请参阅沙盒 [内存快照](/docs/guide/sandbox-snapshots#memory-snapshots) 指南。

## 沙箱和卷

卷是用于 Modal 应用程序的高性能分布式文件系统。沙箱可以附加一个或多个卷，并且对已安装卷的写入会在沙箱生命周期之外持续存在。
一种常见的模式是将单个卷安装到许多沙箱中，每个沙箱写入一个唯一的子目录。使用[子目录挂载](/docs/guide/sandbox-files#mounting-a-subdirectory)，沙盒读取和写入彼此隔离，但卷仍然是用于分析和可观察性的数据的中央存储。例如，每个沙箱可以将日志和工作文档写入其子目录中，以便以后离线聚合和处理。

卷还可以用作公共数据的共享、可变存储，以只读方式附加到应用程序中的所有沙箱。 [目录快照](/docs/guide/sandbox-snapshots#directory-snapshots) 挂载是共享公共数据的另一种方法，但作为不可变快照，它们的更新不太符合人体工程学。

最后，卷是读取和修改非常大的数据集（≥ 1 TiB）的合适方法。

避免每个沙箱或每个代理会话需要一个卷的应用程序架构。卷的设计目的不是像沙箱那样频繁地创建和删除。

## 沙箱和 CloudBucketMount
[`modal.CloudBucketMount`](/docs/sdk/py/latest/CloudBucketMount) 是一个可变卷，允许从云存储桶（例如 AWS S3）读取和写入文件。

CloudBucketMount 允许客户满足 Modal 上的[数据驻留](/docs/guide/data-residency#data-residency-on-modal) 要求，但由于 [CloudBucketMount 限制](/docs/guide/cloud-bucket-mounts#limitations-and-troubleshooting) 以及与卷相比性能较低，我们建议将卷与沙盒一起使用。

## 持久沙箱

<Callout variant="alpha">

使用最新版本的 Modal SDK。持久沙箱可能无法正常工作
预计旧版本。

持久沙箱具有不同的速率限制和总沙箱限制
[常规沙箱](/docs/guide/sandbox-scale#sandbox-scheduling)。请
[联系我们](https://modal.com/slack) 如果您需要加价。

</Callout>

持久沙箱是一个可以暂停和恢复的[沙箱](/docs/guide/sandboxes)。暂停会结束当前会话并为其文件系统创建快照。恢复从该快照启动一个新容器，可能位于不同的主机上。沙箱在会话之间保持相同的身份和配置。
默认情况下，模态沙箱是短暂的。创建沙箱时选择持久性，如下所示。

### 用法

使用幂等入口点命令定义您的沙箱。它在每个会话开始时运行，并且必须能够初始化沙箱或从保存的文件系统恢复其状态。

如果您的入口点需要时间来设置，我们还建议添加[就绪探针](/docs/guide/sandbox-lifecycle#readiness-probes)。在每个会话中，`exec()` 调用和入站隧道连接都会等待探测通过，因此在准备就绪之前它们不会到达沙箱。

<Callout variant="info">

下面显示的创建选项以及暂停和恢复方法是[实验性 SDK API](/docs/guide/feature-maturity#experimental-sdk)。他们的名字和行为可能会改变。
我们建议使用具有此功能的最新 SDK 版本。

</Callout>

默认情况下，`exec()`等 SDK 操作会自动恢复暂停的 Sandbox。读取日志和列出隧道可以在暂停的沙箱上运行，而无需恢复它。有关操作何时报告 `SandboxPaused` 的信息，请参阅[异常类型](#exception-types)。
以下示例等待沙盒的会话停止，通过其 ID 查找沙盒，并隐式恢复它以从上一个会话中读取文件。

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("persistent-sandbox-example", create_if_missing=True)

sb = modal.Sandbox.create(app=app, timeout=None, _experimental_persistent=True)
sb.exec("bash", "-c", "echo hello > /root/state.txt").wait()
sandbox_id = sb.object_id  # "sx-..."

sb._experimental_pause(wait=True)

# Later, possibly from another process, look up the Sandbox by its ID.
sb = modal.Sandbox.from_id(sandbox_id)
p = sb.exec("cat", "/root/state.txt")
print(p.stdout.read())  # "hello\n"

sb.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("persistent-sandbox-example", {
  createIfMissing: true,
});
const image = modal.images.fromRegistry("python:3.13-slim");

let sb = await modal.sandboxes.create(app, image, {
  experimentalPersistent: true,
});
await (await sb.exec(["bash", "-c", "echo hello > /root/state.txt"])).wait();
const sandboxId = sb.sandboxId; // "sx-..."

await sb.experimentalPause({ wait: true });

// Later, possibly from another process, look up the Sandbox by its ID.
sb = await modal.sandboxes.fromId(sandboxId);
const p = await sb.exec(["cat", "/root/state.txt"]);
console.log(await p.stdout.readText()); // "hello\n"

await sb.terminate();
```

{/片段}
{#snippet go()}

```go notest
package main

import (
	"context"
	"fmt"
	"io"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()

	app, _ := mc.Apps.FromName(ctx, "persistent-sandbox-example", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)

	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		ExperimentalPersistent: true,
	})
	write, _ := sb.Exec(ctx, []string{"bash", "-c", "echo hello > /root/state.txt"}, nil)
	write.Wait(ctx, nil)
	sandboxID := sb.SandboxID // "sx-..."

	if err := sb.ExperimentalPause(ctx, &modal.SandboxExperimentalPauseParams{Wait: true}); err != nil {
		panic(err)
	}

	// Later, possibly from another process, look up the Sandbox by its ID.
	sb, _ = mc.Sandboxes.FromID(ctx, sandboxID, nil)
	p, err := sb.Exec(ctx, []string{"cat", "/root/state.txt"}, nil)
	if err != nil {
		panic(err)
	}
	out, _ := io.ReadAll(p.Stdout)
	fmt.Print(string(out)) // "hello\n"

	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

暂停会结束当前会话，而 **终止** 持久沙箱 (`sb.terminate()`) 会以无法再恢复的方式永久结束它。

持久沙箱可能会因显式暂停、会话超时或空闲超时而暂停。

### 响应暂停

当会话停止时，运行时将 `SIGINT` 发送到入口点进程（如果该进程正在运行）。处理信号并在退出之前将需要的任何内存状态保存到磁盘。

### 简历中重置的内容

* **进程和内存状态。** 新容器从头开始运行原始入口点。上一会话中的进程（包括以 `exec()` 开头的命令）不会延续。它们的内存、shell 变量和打开的文件描述符都会丢失。重新启动您仍然需要的任何命令。
* **打开网络连接。** 与旧会话的连接关闭，包括 WebSocket。加密和未加密的隧道地址保持不变。沙箱连接令牌可以跨会话工作，直到过期。一旦您的服务在新会话中侦听，请重新连接。
* **Sidecar 容器。** 恢复后重新创建您需要的任何 Sidecar。

### 配置选项创建持久沙箱时可以选择设置这些。这些选项在 Python 中的 `experimental_options`、JavaScript 中的 `experimentalOptions` 或 Go 中的 `ExperimentalOptions` 中指定。时间值是整秒。

|选项 |默认 |描述 |
| -------------------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `persistent_sandbox_session_timeout` | `3600` |会话持续时间限制，从 10 到 86400 秒。                                                                                                                                                               |
| `persistent_sandbox_session_idle_timeout` | `300` |沙盒暂停之前会话可以空闲多长时间，从 1 到 86400 秒。                                                                                                                              || `drain_timeout_secs` | `60` |在会话停止之前运行 `exec()` 命令可以完成多长时间。新的`exec()`命令在耗尽时被拒绝。必须介于 1 到 600 秒之间，并且短于会话超时。               |
| `resume_on_connect` | `false` |允许与加密或未加密端口的连接，或使用有效令牌向 Sandbox 连接令牌的 URL 发出请求，恢复暂停的 Sandbox。不能与阻止的网络访问或自定义域一起使用。 |

例如，允许会话长达四个小时并在 30 分钟不活动后暂停：

<CodeTabs>
  {#snippet python()}

```python notest
sb = modal.Sandbox.create(
    app=app,
    timeout=None,
    _experimental_persistent=True,
    experimental_options={
        "persistent_sandbox_session_timeout": 4 * 60 * 60,
        "persistent_sandbox_session_idle_timeout": 30 * 60,
    },
)
```

{/片段}
{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  experimentalPersistent: true,
  experimentalOptions: {
    persistent_sandbox_session_timeout: 4 * 60 * 60,
    persistent_sandbox_session_idle_timeout: 30 * 60,
  },
});
```

{/片段}
{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	ExperimentalPersistent: true,
	ExperimentalOptions: map[string]any{
		"persistent_sandbox_session_timeout":      4 * 60 * 60,
		"persistent_sandbox_session_idle_timeout": 30 * 60,
	},
})
```

{/片段} </CodeTabs>
### 需要明确的简历

要要求所有持久沙箱句柄显式恢复，请设置 `MODAL_SANDBOX_EXPLICIT_RESUME=1` 环境变量或在 `.modal.toml` 配置文件中设置 `sandbox_explicit_resume = true`。两者都默认为关闭，因此`exec()`等工作会自动恢复暂停的沙箱。

启用此设置后，`exec()` 等 SDK 操作会报告 `SandboxPaused`，而不是恢复暂停的 Sandbox。显式恢复沙盒，然后重试该操作。此设置目前不会影响隧道连接，隧道连接由`resume_on_connect`单独控制。

### 异常类型

持久性沙箱有时会通过以下异常报告其生命周期状态。 Python SDK 引发它们，JavaScript SDK 抛出它们，Go SDK 将它们作为错误返回。
|例外 |当 |该怎么办 |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `SandboxPaused` |会话已停止或正在关闭，SDK 无法隐式恢复它。当启用 [显式恢复](#requiring-explicit-resume) 时，或者当操作依赖于旧会话的陈旧句柄（例如正在运行的命令或 sidecar）时，就会发生这种情况。 |显式恢复沙盒，然后重试。重新创建您需要的任何进程或 sidecar。如果 `exec()` 命令被中断，请检查是否可以安全地再次运行。如果这种情况经常发生，请增加[`drain_timeout_secs`](#configuration-options)。 || `SandboxTerminatedError` |持久沙箱终止后请求交互。                                                                                                                                                                                                  |启动一个新的沙箱。已终止的沙盒无法恢复。                                                                                                                                                                                        |

### 性能

暂停的持久沙箱可以在短短 100 毫秒内恢复。
一旦运行，持久沙箱就具有与临时沙箱相同的运行时性能。

### 限制

持久沙箱尚不支持以下沙箱功能：

* **标准超时。** 保留常规超时和空闲超时未设置（在 Python 中，显式传递 `timeout=None`）。请改用[实验会话超时选项](#configuration-options)。
* **GPU。** 持久沙箱不支持 GPU。
* **入口点 PTY 和流。** 您不能将 PTY 连接到入口点或直接访问其 stdin、stdout 或 stderr。使用 `exec()` 进行交互式命令，并使用沙箱的日志来读取入口点输出。 SDK的logs方法读取每个会话的日志。
* **内存快照。** 文件系统在会话之间保存，但内存则不然。
* **环境变量和临时凭证。** 使用命名的 [Secret](/docs/guide/secrets) 来传递环境变量。不支持本地定义的 Secret，例如 `Secret.from_dict`。
* **更新正在运行的沙箱。** 不支持更改网络策略或出站策略、更改标签、重命名沙箱以及安装或卸载映像。
* **沙盒状态。** 尚不支持 `Sandbox.status()`。
* **列出整个环境。** 没有应用程序 ID 的 `Sandbox.list()` 会列出当前环境中的每个沙箱（已弃用），并忽略持久沙箱。传递应用程序 ID 以包含它们。
* **HTTP/3 隧道。** 持久沙箱支持加密和未加密的 TCP 隧道，但不支持 HTTP/3。

如果这些限制中有任何一个是阻碍，请通过 [Slack](https://modal.com/slack) 或 <support@modal.com> 联系我们。