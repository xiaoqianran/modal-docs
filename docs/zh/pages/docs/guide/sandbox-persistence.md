<!-- modal-docs: machine-translated zh-CN from English source -->

# 坚持

默认情况下，沙箱是短暂的，但可以使其持久化或与 Modal 的存储和持久性产品组合。

临时沙箱在终止时不会保留内存或文件系统状态。这种短暂性对于某​​些沙箱应用程序来说是可以接受的，并且允许更高的并发性和更低的成本。但很多强化学习的部署和代理应用需要持久化，并且可以采用Modal平台中的多种解决方案。|产品 |状态持续 |关键用例 |
| ---------------------------------------------------------------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------- |
|持久沙箱 |身份、文件系统、配置 |后台特工|
|文件系统快照（包括退出和目录类型）|文件系统 |后台代理、CI/CD |
|内存快照 |内存、文件系统、配置 |计算机使用、冷启动优化、RL 推出抢占。 |
|卷 |文件系统 |集中座席数据管理 || [CloudBucketMount](/docs/guide/cloud-bucket-mounts#cloud-bucket-mounts) |文件系统 |数据驻留；模态之外的备份。                         |
|文件系统API |文件系统 |运行时轻量级文件提取 |

## 何时使用持久沙箱

持久沙箱提供了一种抽象，允许用户长时间（≥1 天）并跨越许多暂停/恢复边界与沙箱进行交互。持久沙箱非常适合云代理、后台代理、预览服务器和开发盒。
临时沙箱非常适合 [CI/CD](/docs/examples/ci-on-modal)、评估、RL 部署和计算机使用。对于这些应用程序，一致的沙箱身份和暂停/恢复是不必要的，并且用例受益于临时沙箱的更快调度和更高并发性。

有关采用和操作持久性沙箱的指南，请参阅[持久性沙箱](#persistent-sandboxes)。

## 沙箱和文件系统快照持久性

文件系统快照是沙箱持久性的主力。 Modal 允许用户对 rootfs、rootfs 子目录和 [sidecars](/docs/guide/sandbox-sidecars#sandbox-sidecars) 进行快照。

快照可以在沙箱的生命周期内创建保存点，并通过在[沙箱退出](/docs/guide/sandbox-snapshots#exit-snapshots)上进行快照来跨多个临时沙箱保持一致、长期运行的代理会话。
文件系统快照是增量的，支持创建和恢复的高并发性（有关数字，请参阅我们的[沙盒规模](/docs/guide/sandbox-scale) 指南）。一个小的差异，比如源代码编辑，可以在几毫秒内生成快照，并在团队和企业计划上“每秒”在数百个新沙箱中进行分叉。

文件系统快照生成标准的[图像](/docs/guide/images#images)，因此它们可以与 Modal 的图像构建 API 互操作。

为了方便地访问文件系统快照的持久性，请查看使用[**持久沙箱**](#persistent-sandboxes)。通过持久沙箱 API 在几毫秒内暂停和恢复的后台代理正在幕后使用文件系统快照。

## 沙箱和内存快照持久化

沙箱内存快照保存沙箱的完整执行状态：正在运行的进程、内存内容以及内核和用户空间内存中加载的所有内容（请注意，拍摄快照时，打开的 TCP 连接将关闭）。
内存快照持久性的一个关键用例是沙盒就绪恢复时间。在解决计算机使用问题时，启动后恢复 Windows 桌面应用程序状态通常成本高昂（>1 分钟延迟）。

任何难以仅从磁盘状态快速恢复的沙箱应用程序都可以从内存快照中受益。

内存快照还有助于 RL 部署管理。通过对所有沙盒程序状态进行快照，可以[在没有命令日志重播的情况下恢复]（https://arxiv.org/pdf/2609.22978）推出会话，并且轨迹可以避免程序状态丢失的偏差。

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
</Callout>

持久沙箱是一个可以暂停和恢复的[沙箱](/docs/guide/sandboxes)。暂停会停止沙箱，保存其文件系统并维护沙箱的身份和配置。

持久沙箱仅在终止时才会被删除。

默认情况下，模态沙箱是短暂的。要创建持久沙箱，请在创建时传递 `_experimental_persistent=True`，如下例所示。

### 用法

创建一个启用 `bool` 选项的持久沙箱，然后暂停并恢复它：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("persistent-sandbox-example", create_if_missing=True)

sb = modal.Sandbox.create(app=app, timeout=None, _experimental_persistent=True)
sb.exec("bash", "-c", "echo hello > /root/state.txt").wait()

sb._experimental_pause()
sb._experimental_resume()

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

const sb = await modal.sandboxes.create(app, image, {
  experimentalPersistent: true,
});
await (await sb.exec(["bash", "-c", "echo hello > /root/state.txt"])).wait();

await sb.experimentalPause();
await sb.experimentalResume();

const p = await sb.exec(["cat", "/root/state.txt"]);
console.log(await p.stdout.readText()); // "hello\n"

await sb.terminate();
```

{/片段} </CodeTabs>
暂停会结束沙箱的当前会话，而不是沙箱本身，并且 `terminate()` 会永久停止持久沙箱。一旦终止，就无法再恢复。

### 性能

暂停的持久沙箱可以在 100 毫秒内恢复。

一旦运行，持久沙箱的运行时性能与临时沙箱相同。

### 限制

持久沙箱尚不支持以下沙箱功能：

* **自定义超时。** 设置 `timeout` 或 `idle_timeout` 被拒绝（在 Python 中，传递 `timeout=None`）。默认情况下，每个会话在空闲时最多运行 1 小时或 5 分钟，然后沙盒会自动暂停；您可以通过 `experimental_options`（`persistent_sandbox_session_timeout` 和 `persistent_sandbox_session_idle_timeout`）将其配置为最长 24 小时。需要运行会话的操作（例如`exec()`）会在暂停时引发`SandboxPaused`，并且需要显式恢复（Python 中为`_experimental_resume()`，JavaScript 中为`experimentalResume()`）。
* **名称和列表。** 持久沙箱无法命名，也无法使用`from_name`或`list`查找（使用`from_id`通过沙箱ID重新连接）。
* **GPU。** 在 alpha 和 beta 期间，不支持将 GPU 与持久沙箱结合使用。
* **内存快照。** 在暂停和恢复之间仅保留文件系统。计划于 2027 年第一季度提供内存快照支持。
* **环境变量和标签。** 使用 [Secret](/docs/guide/secrets) 来传递环境变量。
* **临时凭证。** Secret 必须存储在服务器端，因此不支持本地定义的 Secret，例如 `Secret.from_dict`。
* **更新正在运行的沙箱。** 不支持更改网络策略或出站策略、重命名沙箱以及安装或卸载映像。
* **Sidecar 容器** 尚未延续到恢复时开始的会话。

如果这些限制中有任何一个是阻碍，请通过 [Slack](https://modal.com/slack) 或 <support@modal.com> 联系我们。