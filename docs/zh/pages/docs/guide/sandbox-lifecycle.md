<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒生命周期

本页介绍了沙箱如何从创建到终止：它的状态
通过，为什么终止，如何控制什么时候停止，什么时候停止
已准备好使用。

## 州

沙箱可以具有以下生命周期状态：

|状态|意义|| ------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `created` | Modal 接受了请求并为沙盒分配了一个 ID。正在等待安排。                                |
| `scheduled` | Modal 将沙箱分配给正在准备其资源和容器的工作人员。                                  |
| `starting` |容器的入口点正在运行。                                                                                   |
| `ready` | [就绪探测](#readiness-probes) 成功。 （对于没有探测器的沙箱，在`starting`之后立即发生。）
| `terminating` |沙盒收到关闭信号并正在关闭。                                                             |
| `terminated` |沙盒已停止运行。检查其 [`termination_reason`](#termination-reasons) 以了解原因。                      |

要读取沙箱当前的生命周期状态，请调用
[`Sandbox.status()`](/docs/sdk/py/latest/Sandbox#status)。它返回一个 `SandboxStatus` ，其
`state`字段是当前的生命周期状态，其`since`字段是Sandbox时的状态
进入了那种状态。它的`is_running`字段是`True`，而沙箱是`starting`，`ready`，
或`terminating`。

<CodeTabs>{#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(app=sb_app)

status = sb.status()
print(status.state)  # For example, SandboxState.SCHEDULED
print(status.since)  # When the Sandbox entered that state
print(status.is_running)  # False until the Sandbox reaches `starting`
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(app=sb_app)

status = await sb.status.aio()
print(status.state)  # For example, SandboxState.SCHEDULED
print(status.since)  # When the Sandbox entered that state
print(status.is_running)  # False until the Sandbox reaches `starting`
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);

const status = await sb.status();
console.log(status.state); // For example, "scheduled"
console.log(status.since); // When the Sandbox entered that state
console.log(status.isRunning); // false until the Sandbox reaches `starting`
```

{/片段}

{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)

status, _ := sb.Status(ctx, nil)
fmt.Println(status.State)     // For example, scheduled
fmt.Println(status.Since)     // When the Sandbox entered that state
fmt.Println(status.IsRunning) // false until the Sandbox reaches `starting`
```

{/片段} </CodeTabs>

有关沙箱终止原因的更多信息，您可以检查其
[`termination_reason`]（#终止原因）和`exit_code`。

## 终止原因

`terminating` 或 `terminated` 的沙箱有一个终止原因来解释原因。
以下是可能的终止原因：

|终止原因 |意义|
| -------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `exited` |入口点自行退出，代码为 0。
| `failed` |入口点自行退出并带有非零代码。                                                                 || `start_failed` |沙箱无法启动，例如因为无法安装卷或无法恢复快照。   |
| `scheduling_timeout` |沙箱未及时分配给工作人员，例如因为容量不可用。 （仅限 GPU 沙盒。）
| `user_terminated` |沙盒通过 SDK 或仪表板显式终止。                                                   |
| `app_stopped` |沙盒的应用程序已停止。                                                                                        |
| `timeout` |沙箱达到其配置的`timeout`。                                                                         |
| `idle_timeout` |沙箱达到其配置的`idle_timeout`。                                                                    |
| `preempted` | Modal 抢占了沙盒或其主机。 （仅限 GPU 沙盒。）
| `memory_contention` |沙箱超出了其内存请求，而其主机内存不足。                                             |
| `memory_thrashing` |沙箱在其极限内存回收上花费了太多时间。                                                       || `memory_limit` |沙盒超出了其内存限制。                                                                                |
| `platform_error` |平台错误停止了沙盒。检查状态消息以获取详细信息（如果可用）。                            |
| `security_policy` |违反安全策略停止了沙盒。                                                                      |
| `spend_limit` |工作空间或环境已达到其支出限制。                                                                 |

[`Sandbox.status()`](/docs/sdk/py/latest/Sandbox#status) 在其报告中报告终止原因
`termination_reason`领域。一些终止原因在人类可读的文档中提供了更多详细信息
`message`领域。

一旦沙盒为`terminated`，`exit_code`字段将保存其入口点的退出代码。
这包括未自行退出的沙箱：入口点被中断或
killed 报告代码，例如 130 或 137。仅当没有退出代码时，`exit_code` 才是 `None`
报告，例如因为沙盒从未启动。

`terminated_with_error` 字段告诉您终止的沙盒是否以错误结束，而无需
必须符合个人终止原因。它是`None`，直到沙盒是`terminated`。之后，终止原因为`exited`、`user_terminated`时为`False`，
`idle_timeout`、或 `app_stopped` 以及 `True` 出于各种其他原因。

`terminated_with_error` 取决于终止原因，而不是退出代码。一个沙盒
你自己终止并没有以错误结束，即使它的入口点以非零代码退出
当它被中断时。达到 `timeout` 的沙盒以错误结束，而达到 `timeout` 的沙盒则以错误结束
没有达到`idle_timeout`。当您只需要知道是否
出了问题，因为添加了新的终止原因后其含义保持不变。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
# The entrypoint exits on its own with a nonzero code
sb = modal.Sandbox.create("sh", "-c", "exit 3", app=sb_app)
sb.wait()

status = sb.status()
print(status.termination_reason)  # SandboxTerminationReason.FAILED
print(status.exit_code)  # 3
print(status.terminated_with_error)  # True
```

{/片段}
{#snippet python\_async()}

```python fixture:sb_app
# The entrypoint exits on its own with a nonzero code
sb = await modal.Sandbox.create.aio("sh", "-c", "exit 3", app=sb_app)
await sb.wait.aio()

status = await sb.status.aio()
print(status.termination_reason)  # SandboxTerminationReason.FAILED
print(status.exit_code)  # 3
print(status.terminated_with_error)  # True
```

{/片段}

{#snippet javascript()}

```javascript notest
// The entrypoint exits on its own with a nonzero code
const sb = await modal.sandboxes.create(app, image, {
  command: ["sh", "-c", "exit 3"],
});
await sb.wait();

const status = await sb.status();
console.log(status.terminationReason); // "failed"
console.log(status.exitCode); // 3
console.log(status.terminatedWithError); // true
```

{/片段}

{#snippet go()}

```go notest
// The entrypoint exits on its own with a nonzero code
sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command: []string{"sh", "-c", "exit 3"},
})
sb.Wait(ctx, nil)

status, _ := sb.Status(ctx, nil)
fmt.Println(status.TerminationReason) // failed
if status.ExitCode != nil {
	fmt.Println(*status.ExitCode) // 3
}
if status.TerminatedWithError != nil {
	fmt.Println(*status.TerminatedWithError) // true
}
```

{/片段} </CodeTabs>

## 超时

沙箱的默认最长生命周期为 5 分钟。您可以通过传递来更改此设置
`timeout` 长达 24 小时的 `Sandbox.create(...)` 功能。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(app=sb_app, timeout=10*60)  # 10 minutes
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(app=sb_app, timeout=10*60)  # 10 minutes
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  timeoutMs: 10 * 60 * 1000, // 10 minutes
});
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Timeout: 10 * time.Minute,
})
```

{/片段} </CodeTabs>

如果您需要沙盒运行超过 24 小时，我们建议使用[文件系统快照](/docs/guide/sandbox-snapshots) 保留其状态，
然后使用后续沙箱从该快照恢复。

## 空闲超时

沙箱也可以在一段时间不活动后自动终止 - 您可以通过设置 `idle_timeout` 参数来做到这一点。如果满足以下任一条件，则沙盒被视为处于活动状态：

1.它有一个正在运行的活动[命令](/docs/guide/sandbox-spawn)（通过[`sb.exec(...)`](/docs/sdk/py/latest/Sandbox#exec)）
2.它的标准输入正在被写入（通过[`sb.stdin.write()`](/docs/sdk/py/latest/Sandbox#stdin)）
3. 它在其中一个[隧道](/docs/guide/tunnels) 上有一个开放的 TCP 连接

## 就绪探针
沙盒启动后，您通常需要在沙盒启动之前运行自定义初始化逻辑
准备使用 - 使用 `git pull` 提取代码，安装依赖项，启动服务器，
编写配置文件或其他未烘焙到映像中的设置。就绪探针
为您提供一种跟踪初始化何时完成的方法，因此您不必构建
轮询或向自己发出信号。 Modal 还使用探测结果为您提供
可观察到此启动阶段通常需要多长时间。

就绪探测是检查 Modal 是否在沙箱内自动运行
可配置的间隔。在沙盒上调用 `wait_until_ready()` 将被阻止，直到
探测成功，或者如果未配置探测，则在沙盒启动时成功。

有两种类型的就绪探针：

* **TCP 探测** — 检查沙箱内的 TCP 端口是否正在接受连接。
  当您的启动逻辑包括启动服务器时，这是最常见的选择。
* **Execprobe** — 在沙箱内运行任意命令，并在以下情况下成功：
  命令退出，状态代码为 0。将此用于任何其他就绪条件：检查
  文件存在，验证安装脚本是否已完成，确认依赖关系
安装等

两种探头类型都接受一个`interval_ms`参数（默认值：100ms）来控制如何
通常会重试该检查，直到成功为止。

### TCP 就绪探测

当您的 Sandbox 启动服务器并且您想要等到
它正在监听一个端口：

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(
    "python3", "-m", "http.server", "8080",
    readiness_probe=modal.Probe.with_tcp(8080),
    app=sb_app,
)

# Blocks until port 8080 is accepting connections
sb.wait_until_ready()

# The server is now ready — interact with it via tunnels, exec, etc.
sb.terminate()
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(
    "python3", "-m", "http.server", "8080",
    readiness_probe=modal.Probe.with_tcp(8080),
    app=sb_app,
)

# Blocks until port 8080 is accepting connections
await sb.wait_until_ready.aio()

# The server is now ready — interact with it via tunnels, exec, etc.
await sb.terminate.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient, Probe } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("my-app", { createIfMissing: true });
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image, {
  command: ["python3", "-m", "http.server", "8080"],
  readinessProbe: Probe.withTcp(8080),
});

// Blocks until port 8080 is accepting connections
await sb.waitUntilReady();

// The server is now ready — interact with it via tunnels, exec, etc.
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
package main

import (
	"context"
	"time"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()

	app, _ := mc.Apps.FromName(ctx, "my-app", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)
	probe, _ := modal.NewTCPProbe(8080, nil)

	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		Command:        []string{"python3", "-m", "http.server", "8080"},
		ReadinessProbe: probe,
	})

	// Blocks until port 8080 is accepting connections
	sb.WaitUntilReady(ctx, 5*time.Minute)

	// The server is now ready — interact with it via tunnels, exec, etc.
	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

### 执行就绪探测

当准备情况取决于 TCP 端口以外的其他因素时，请使用 exec 探针 — 例如例如，等待文件创建或安装脚本完成：

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(
    "bash", "-c", "sleep 5 && touch /tmp/ready && sleep 3600",
    readiness_probe=modal.Probe.with_exec(
        "sh", "-c", "test -f /tmp/ready",
        interval_ms=250,
    ),
    app=sb_app,
)

# Blocks until "test -f /tmp/ready" exits with code 0
sb.wait_until_ready()

# The sandbox is now ready
p = sb.exec("cat", "/tmp/ready")
sb.terminate()
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(
    "bash", "-c", "sleep 5 && touch /tmp/ready && sleep 3600",
    readiness_probe=modal.Probe.with_exec(
        "sh", "-c", "test -f /tmp/ready",
        interval_ms=250,
    ),
    app=sb_app,
)

# Blocks until "test -f /tmp/ready" exits with code 0
await sb.wait_until_ready.aio()

# The sandbox is now ready
p = await sb.exec.aio("cat", "/tmp/ready")
await sb.terminate.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient, Probe } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("my-app", { createIfMissing: true });
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image, {
  command: ["bash", "-c", "sleep 5 && touch /tmp/ready && sleep 3600"],
  readinessProbe: Probe.withExec(["sh", "-c", "test -f /tmp/ready"], {
    intervalMs: 250,
  }),
});

// Blocks until "test -f /tmp/ready" exits with code 0
await sb.waitUntilReady();

// The sandbox is now ready
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
package main

import (
	"context"
	"time"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()

	app, _ := mc.Apps.FromName(ctx, "my-app", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)
	probe, _ := modal.NewExecProbe(
		[]string{"sh", "-c", "test -f /tmp/ready"},
		&modal.ExecProbeParams{Interval: 250 * time.Millisecond},
	)

	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		Command:        []string{"bash", "-c", "sleep 5 && touch /tmp/ready && sleep 3600"},
		ReadinessProbe: probe,
	})

	// Blocks until "test -f /tmp/ready" exits with code 0
	sb.WaitUntilReady(ctx, 5*time.Minute)

	// The sandbox is now ready
	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

**注意：** 就绪探针最多运行 5 分钟。如果探头没有
在该窗口内成功，`wait_until_ready()`将提高
`modal.exception.TimeoutError`。这是 Modal 自己的错误类而不是
内置`TimeoutError`，所以裸露的`except TimeoutError`无法捕获它。探头
超时不会自动终止沙盒 - 您可能想要捕获
如果从未准备就绪，则会出现错误并显式终止沙箱：

<CodeTabs>
  {#snippet python()}

```python notest
try:
    sb.wait_until_ready()
except modal.exception.TimeoutError:
    print("Sandbox failed to become ready")
    sb.terminate()
```

{/片段}

{#snippet python\_async()}

```python notest
try:
    await sb.wait_until_ready.aio()
except modal.exception.TimeoutError:
    print("Sandbox failed to become ready")
    await sb.terminate.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
try {
  await sb.waitUntilReady();
} catch (err) {
  console.log("Sandbox failed to become ready");
  await sb.terminate();
}
```

{/片段}

{#snippet go()}

```go notest
if err := sb.WaitUntilReady(ctx, 5*time.Minute); err != nil {
	fmt.Println("Sandbox failed to become ready")
	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

沙箱终止后调用`wait_until_ready()`将引发
错误。如果沙箱已经准备好，该方法立即返回。