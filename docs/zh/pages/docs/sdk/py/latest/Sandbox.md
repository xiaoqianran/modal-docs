<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙盒

```python
class Sandbox(modal.object.Object)
```

`Sandbox` 对象可让您与正在运行的沙箱进行交互。这个API与Python的类似
[asyncio.subprocess.Process](https://docs.python.org/3/library/asyncio-subprocess.html#asyncio.subprocess.Process)。

请参阅[指南](https://modal.com/docs/guide/sandbox)了解如何生成和使用沙箱。

## 水合物

```python
hydrate(self, client=None)
```

## 创建

```python
create(*args, app=None, name=None, tags=None, image=None, env=None,
    secrets=None, timeout=300, idle_timeout=None, workdir=None, gpu=None,
    cloud=None, region=None, cpu=None, memory=None, runtime=None,
    block_network=False, outbound_cidr_allowlist=None,
    outbound_domain_allowlist=None, outbound_policy=None,
    _experimental_outbound_policy=None, inbound_cidr_allowlist=None, volumes={},
    pty=False, encrypted_ports=[], h2_ports=[], unencrypted_ports=[],
    custom_domain=None, proxy=None, include_oidc_identity_token=False,
    readiness_probe=None, verbose=False, experimental_options=None,
    _experimental_enable_snapshot=False, _experimental_persistent=False,
    client=None, environment_name=None, pty_info=None, cidr_allowlist=None)
```

创建一个新的沙箱来运行不受信任的任意代码。

Sandbox对应的容器将被异步创建。

**参数**

<Parameter name="*args" type="str" description="Set the CMD of the Sandbox, overriding any CMD of the container image." />
<Parameter name="app" type="&quot;modal.app._App | None&quot;" defaultValue="None" description="Associate the sandbox with an app. Required unless creating from a container." />
<Parameter name="name" type="str | None" defaultValue="None" description="Optionally give the sandbox a name. Unique within an app." />
<Parameter name="tags" type="dict[str, str] | None" defaultValue="None" description="Tags to assign to the Sandbox." />
<Parameter name="image" type="_Image | None" defaultValue="None" description="The image to run as the container for the sandbox." />
<Parameter name="env" type="dict[str, str | None] | None" defaultValue="None" description="Environment variables to set in the Sandbox." />
<Parameter name="secrets" type="Collection[_Secret] | None" defaultValue="None" description="Secrets to inject into the Sandbox as environment variables." />
<Parameter name="timeout" type="int | None" defaultValue="300" description="Maximum lifetime of the sandbox in seconds." />
<Parameter name="idle_timeout" type="int | None" defaultValue="None" description="The amount of time in seconds that a sandbox can be idle before being terminated." />
<Parameter name="workdir" type="str | None" defaultValue="None" description="Working directory of the sandbox." />
<Parameter name="gpu" type="str | list[str] | None" defaultValue="None" description="GPU reservation for the sandbox, either a single GPU type or a list of types." />
<Parameter name="cloud" type="str | None" defaultValue="None" description="Cloud provider for the sandbox." />
<Parameter name="region" type="str | Sequence[str] | None" defaultValue="None" description="Region or regions to run the sandbox on." />
<Parameter name="cpu" type="float | tuple[float, float] | None" defaultValue="None" description="Specify, in fractional CPU cores, how many CPU cores to request. Or, pass (request, limit) to additionally specify a hard limit in fractional CPU cores. CPU throttling will prevent a container from exceeding its specified limit. Modal Sandboxes support bursting above the CPU request, so most users don&#x27;t need to specify a request." />
<Parameter name="memory" type="int | tuple[int, int] | None" defaultValue="None" description="Specify, in MiB, a memory request which is the minimum memory required. Or, pass (request, limit) to additionally specify a hard limit in MiB. Modal Sandboxes support bursting above the memory request, so most users don&#x27;t need to specify a request." />
<Parameter name="runtime" type="SandboxRuntime | None" defaultValue="None" description="Runtime under which the Sandbox executes, or None to let Modal pick." />
<Parameter name="block_network" type="bool" defaultValue="False" description="Whether to block network access." />
<Parameter name="outbound_cidr_allowlist" type="Sequence[str] | None" defaultValue="None" description="Deprecated: use ⟦T70⟧ with a ⟦T71⟧ route. List of CIDRs the sandbox is allowed to access. If None, all CIDRs are allowed." />
<Parameter name="outbound_domain_allowlist" type="Sequence[str] | None" defaultValue="None" description="Deprecated: use ⟦T72⟧ with a ⟦T73⟧ route, or a ⟦T74⟧ route for HTTPS-specific features. List of domain names the sandbox is allowed to access. Supports wildcard prefixes (`⟦T75⟧⟦T76⟧⟦T77⟧` allows all domains." />
<Parameter name="outbound_policy" type="_OutboundPolicy | None" defaultValue="None" description="Routes that control which outbound network traffic from the Sandbox is allowed. HTTPS routes can also set headers on matching requests, with values from named Secrets that are never visible inside the Sandbox. See ⟦T78⟧. Cannot be combined with ⟦T79⟧, ⟦T80⟧, ⟦T81⟧ or ⟦T82⟧. Can be replaced later with ⟦T83⟧." />
<Parameter name="_experimental_outbound_policy" type="_ExperimentalOutboundPolicy | None" defaultValue="None" description="Deprecated, and removed in modal 1.8.0: use ⟦T84⟧ with ⟦T85⟧ routes. Configuration for replacing headers in outbound HTTPS requests from the Sandbox. See ⟦T86⟧." />
<Parameter name="inbound_cidr_allowlist" type="Sequence[str] | None" defaultValue="None" description="List of CIDRs allowed to connect inbound to the sandbox (encrypted tunnels and connection tokens). If None, all CIDRs are allowed." />
<Parameter name="volumes" type="dict[str | os.PathLike, _Volume | _CloudBucketMount]" defaultValue="&#123;&#125;" description="Mount points for Modal Volumes and CloudBucketMounts." />
<Parameter name="pty" type="bool" defaultValue="False" description="Enable a PTY for the Sandbox entrypoint command. When enabled, all output (stdout and stderr from the process) is multiplexed into stdout, and the stderr stream is effectively empty." />
<Parameter name="encrypted_ports" type="Sequence[int]" defaultValue="[]" description="List of ports to tunnel into the sandbox. Encrypted ports are tunneled with TLS." />
<Parameter name="h2_ports" type="Sequence[int]" defaultValue="[]" description="List of encrypted ports to tunnel into the sandbox, using HTTP/2." />
<Parameter name="unencrypted_ports" type="Sequence[int]" defaultValue="[]" description="List of ports to tunnel into the sandbox without encryption." />
<Parameter name="custom_domain" type="str | None" defaultValue="None" description="Allow connections to the Sandbox via a subdomain of this parent rather than a default Modal domain." /><Parameter name="proxy" type="_Proxy | None" defaultValue="None" description="Reference to a Modal Proxy to use in front of this Sandbox." />
<Parameter name="include_oidc_identity_token" type="bool" defaultValue="False" description="If True, the sandbox will receive a MODAL_IDENTITY_TOKEN env var for OIDC-based auth." />
<Parameter name="readiness_probe" type="Probe | None" defaultValue="None" description="Probe used to determine when the Sandbox is ready. If not configured, the Sandbox is ready when it starts." />
<Parameter name="verbose" type="bool" defaultValue="False" description="Enable verbose logging for sandbox operations." />
<Parameter name="experimental_options" type="dict[str, Any] | None" defaultValue="None" description="Experimental options to pass to the sandbox." />
<Parameter name="_experimental_enable_snapshot" type="bool" defaultValue="False" description="Enable memory snapshots." />
<Parameter name="client" type="_Client | None" defaultValue="None" description="Modal Client to use for the sandbox." />
<Parameter name="environment_name" type="str | None" defaultValue="None" description="*DEPRECATED* Optionally override the default environment" />
<Parameter name="pty_info" type="api_pb2.PTYInfo | None" defaultValue="None" description="*DEPRECATED* Use ⟦T87⟧ instead. ⟦T88⟧ will override ⟦T89⟧." />
<Parameter name="cidr_allowlist" type="Sequence[str] | None" defaultValue="None" description="*DEPRECATED* Use outbound_cidr_allowlist instead." />

**退货**

代表创建的沙箱的`Sandbox`对象，可用于与沙箱交互。

**加薪**

* `AlreadyExistsError`：如果已存在同名沙箱。

**使用**

```python
app = modal.App.lookup('sandbox-hello-world', create_if_missing=True)
sandbox = modal.Sandbox.create("echo", "hello world", app=app)
print(sandbox.stdout.read())
sandbox.wait()
```

## 分离

```python
detach(self)
```

断开客户端与沙箱的连接并清理与该连接关联的资源。

确保仅在与沙箱交互完成后才调用 `detach`。拨打`detach`后，
任何使用 Sandbox 对象的操作都不再保证有效。如果你想继续互动
对于正在运行的沙箱，使用 `Sandbox.from_id` 获取新的沙箱对象。

此方法不会中断或等待沙箱上正在运行的并发操作。资源有
这些操作完成后立即关闭。

## 来自\_name

```python
from_name(app_name, name, *, environment_name=None, include_terminated=False,
    client=None)
```

从已部署的应用程序中按名称获取正在运行的沙箱。

沙箱的名称是传递给 `Sandbox.create` 的 `name` 参数。

**参数**

<Parameter name="app_name" type="str" description="Name of the deployed app to look up the sandbox under." />
<Parameter name="name" type="str" description="Sandbox name to resolve." />
<Parameter name="environment_name" type="str | None" defaultValue="None" description="Optional environment name for the lookup; defaults to the configured environment." />
<Parameter name="include_terminated" type="bool" defaultValue="False" description="If set to ⟦T97⟧ and no Sandbox with the name is currently running, the most recent terminated Sandbox will be returned instead." />
<Parameter name="client" type="_Client | None" defaultValue="None" description="Modal client to use for the RPC; defaults to ⟦T98⟧ when omitted." />

**退货**

正在运行的沙箱的 `Sandbox` 句柄，或最近终止的沙箱句柄
`include_terminated=True`。

**加薪**

* `NotFoundError`：如果不存在与给定名称匹配的沙箱。## 来自\_id

```python
from_id(cls, sandbox_id, client=None)
```

根据先前创建的 Sandbox 的 id 构造 Sandbox 句柄。

此操作不会运行沙盒的任何服务器端验证或状态检查。
可以使用`.object_id`访问沙箱对象的ID。

**参数**

<Parameter name="sandbox_id" type="str" description="Sandbox object ID to attach to." />
<Parameter name="client" type="&quot;modal.client.Client | None&quot;" defaultValue="None" description="Modal client to use for operations; defaults to the environment client when omitted." />

**退货**

`Sandbox` 手柄。

## 获取\_标签

```python
get_tags(self)
```

从服务器获取当前附加到此沙箱的任何标签（键值对）。

**退货**

标签作为从标签名称到标签值的映射。

## 设置\_标签

```python
set_tags(self, tags, *, client=None)
```

在沙盒上设置标签（键值对）。标签可用于过滤`Sandbox.list`中的结果。
设置标签会替换沙箱的整个标签集；传递一个空字典会清除所有标签。

标签只能在沙箱运行时设置。一旦沙箱终止，
它的标签仍然可以用`get_tags`读取，但不能再更改。

**参数**

<Parameter name="tags" type="dict[str, str]" description="Tag names and values to set on this sandbox." />
<Parameter name="client" type="_Client | None" defaultValue="None" description="Deprecated. Prefer setting the client when creating or re-attaching to the sandbox." />

**加薪**

* `ConflictError`：如果沙盒已经终止。

## 设置出站策略

```python
set_outbound_policy(self, outbound_policy)
```

替换正在运行的沙箱的出站策略。

新策略替换了沙盒的整个出站网络配置：`outbound_policy`
它是用其 `outbound_cidr_allowlist` 和 `outbound_domain_allowlist` 创建或最后设置的，并且它是`_experimental_outbound_policy`。 `inbound_cidr_allowlist` 不变。成立
新策略不允许的连接将被终止。

`allow_tls_decryption`在沙盒创建时就被修复了，所以新策略必须保留它：
`True` 如果沙箱是使用允许 TLS 解密的 `outbound_policy` 创建的，或者使用
`_experimental_outbound_policy`，`False` 否则。

使用 `block_network=True` 创建的沙箱失败。一旦设置了沙箱的出站策略
这样，其出站允许列表和实验性出站策略就无法再更新，并且无法再更新。
不再是内存快照。

如果沙盒仍在启动，则会等待大约一分钟。一个已经完成的沙箱
无法更新。每个沙箱的更新速率受到限制。

**参数**

<Parameter name="outbound_policy" type="_OutboundPolicy" description="The new policy to apply." />

## 快照\_文件系统

```python
snapshot_filesystem(self, timeout=55, *, ttl=30 * 24 * 3600)
```

快照沙箱的文件系统。

**参数**

<Parameter name="timeout" type="int" defaultValue="55" description="Maximum time in seconds to wait for the snapshot operation. If the snapshot does not return within that window, the call is cancelled and ⟦T118⟧ is raised." />
<Parameter name="ttl" type="int | None" defaultValue="30 * 24 * 3600" description="The resulting Image is retained for ⟦T119⟧ seconds (default: 30 days). Pass ⟦T120⟧ to retain the image indefinitely." />

**退货**

一个 [`Image`](https://modal.com/docs/sdk/py/latest/Image) 对象，可用于生成新对象
具有相同文件系统的沙箱。

##挂载\_image

```python
mount_image(self, path, image, *, encryption_key=None,
    _experimental_encryption_key=None)
```

将镜像挂载到正在运行的沙箱中的指定路径。

`path` 应该是一个**不是**根路径（`/`）的目录。如果路径不存在
它将被创建。如果存在且包含数据，则替换之前的目录
由山。`image`参数支持任何具有对象ID的图像，包括：

* 使用`image.build()`构建的图像
* 通过 ID 引用的图像，例如`Image.from_id(...)`
* 文件系统/目录快照，例如由`.snapshot_directory()`或`.snapshot_filesystem()`创建
* 使用`Image.from_scratch()`创建的空图像

**参数**

<Parameter name="path" type="PurePosixPath | str" description="Absolute mount point directory inside the sandbox (not ⟦T130⟧)." />
<Parameter name="image" type="_Image" description="Image to mount at ⟦T131⟧ (must be built, referenced by ID, or snapshot-based as described above)." />
<Parameter name="encryption_key" type="bytes | None" defaultValue="None" description="Customer-supplied key used to decrypt the Image, if it was encrypted with one." />

**使用**

```py notest
user_project_snapshot: Image = sandbox_session_1.snapshot_directory("/user_project")

# You can later mount this snapshot to another Sandbox:
sandbox_session_2 = modal.Sandbox.create(...)
sandbox_session_2.mount_image("/user_project", user_project_snapshot)
sandbox_session_2.filesystem.list_files("/user_project")
```

## 卸载\_image

```python
unmount_image(self, path)
```

从正在运行的沙箱中卸载以前安装的映像。

`path` 必须是传递给 `.mount_image()` 的确切安装点。
卸载后，该路径下的底层沙盒文件系统变为
再次可见。

**参数**

<Parameter name="path" type="PurePosixPath | str" description="Absolute mount point directory to unmount." />

## 快照\_目录

```python
snapshot_directory(self, path, *, timeout=55, ttl=30 * 24 * 3600,
    encryption_key=None, _experimental_encryption_key=None)
```
对正在运行的沙箱中的目录进行快照，用其内容创建一个新图像。

`timeout` 如果快照未在该窗口内返回，则调用被取消
并且`modal.exception.TimeoutError`升高。

`ttl` 生成的图像保留 `ttl` 秒（默认值：30 天）
通过`ttl=None`无限期保留图像。

**参数**

<Parameter name="path" type="PurePosixPath | str" description="Absolute path of the directory inside the sandbox to snapshot." />
<Parameter name="encryption_key" type="bytes | None" defaultValue="None" description="Customer-supplied key used to encrypt the snapshot. Omit to use Modal-managed encryption." />

**退货**

包含目录内容的`Image`。

**使用**

```py notest
user_project_snapshot: Image = sandbox_session_1.snapshot_directory("/user_project")

# You can later mount this snapshot to another Sandbox:
sandbox_session_2 = modal.Sandbox.create(...)
sandbox_session_2.mount_image("/user_project", user_project_snapshot)
sandbox_session_2.filesystem.list_files("/user_project")
```

## 等待

```python
wait(self, raise_on_termination=True)
```

等待沙箱完成运行。

**参数**

<Parameter name="raise_on_termination" type="bool" defaultValue="True" description="If True, raise when the sandbox is terminated externally." />

## 等待\_直到\_准备好

```python
wait_until_ready(self, *, timeout=300)
```

等待沙盒准备就绪。一旦探针通过，带有就绪探针的沙箱就准备好了；
没有沙箱的沙箱一旦启动就准备好了。

**参数**

<Parameter name="timeout" type="int" defaultValue="300" description="Maximum time in seconds to wait for readiness." />

**使用**

```py notest
app = modal.App.lookup('sandbox-wait-until-ready', create_if_missing=True)
sandbox = modal.Sandbox.create(
    "python3", "-m", "http.server", "8080",
    readiness_probe=modal.Probe.with_tcp(8080),
    app=app,
)
sandbox.wait_until_ready()
```

## 隧道

```python
tunnels(self, timeout=50)
```

获取沙箱的隧道元数据。

注意：在客户端 [v0.64.153](https://modal.com/docs/sdk/py/changelog#064153-2024-09-30) 之前，此
返回 `TunnelData` 对象的列表。

**参数**

<Parameter name="timeout" type="int" defaultValue="50" description="Maximum time in seconds to wait for tunnel metadata when not already cached." />

**退货**

将容器端口映射到`Tunnel`元数据的字典。

**加薪**

* `SandboxTimeoutError`：如果超时后隧道不可用。

## 创建\_connect\_token

```python
create_connect_token(self, user_metadata=None, port=8080)
```

创建用于与沙箱建立 HTTP 连接的令牌。
接受可选的 user\_metadata 字符串或字典来与令牌关联。这个元数据
将请求转发到沙箱时，将由代理添加到标头中。
还接受请求将被路由到的端口。

**参数**

<Parameter name="user_metadata" type="str | dict[str, Any] | None" defaultValue="None" description="Optional JSON-serializable metadata or string stored with the connect token." />
<Parameter name="port" type="int" defaultValue="8080" description="Optional container port that requests are routed to when using this token." />

**退货**

用于通过 HTTP 连接到沙箱的 URL 和令牌凭据。

## 重新加载\_volumes

```python
reload_volumes(self, *, timeout=55)
```

重新加载沙箱中安装的所有卷。

v1.1.0 中添加。

阻塞直到重新加载完成，或者在超时时引发`modal.exception.TimeoutError`（重新加载
可能仍会在后台完成）。

**参数**

<Parameter name="timeout" type="int" defaultValue="55" description="Defaults to 55 seconds." />

## 终止

```python
terminate(self, *, wait=False)
```

终止沙盒执行。

如果沙箱已经完成运行，则这是无操作。

**参数**

<Parameter name="wait" type="bool" defaultValue="False" description="If True, block until termination completes and return the exit code." />

**退货**

`wait`为True时的沙箱退出代码；否则无。

## 民意调查

```python
poll(self)
```

检查沙盒是否已完成运行。

**退货**

`None` 如果沙盒仍在运行，否则退出代码。

## 状态

```python
status(self)
```

获取沙箱生命周期状态的快照。

首选返回的 `SandboxStatus` 上的谓词（`is_running` 和
`terminated_with_error`) 用于生命周期决策。检查特定状态或终止
原因，将`state`或`termination_reason`与`==`进行比较；他们持有最接近的值
客户端识别的版本。对于显示和记录，请使用 `state_name` 和
`termination_reason_name`，其保存的值与报告的完全相同。

**退货**

沙盒当前的`SandboxStatus`。

**使用**

```py notest
status = sb.status()
if status.termination_reason == modal.types.SandboxTerminationReason.PREEMPTED:
    sb = modal.Sandbox.create(...)  # Retry on a new host
```

## 进程

```python
processes: ProcessManager
```

访问过程以`Sandbox.exec()`开始。

### 进程.get

```python
get(self, process_id, *, text=True)
```

恢复此沙箱中以`Sandbox.exec()`启动的进程。

进程退出后最多可以恢复 600 秒，只要
因为沙箱仍在运行。

Stdout 和 stderr 默认为文本模式。设置 `text=False` 来读取字节。保存沙箱的`object_id`和`process.object_id`的进程ID
当你开始这个过程时。在另一个程序中，使用保存的 ID：

```python notest
sandbox = modal.Sandbox.from_id(saved_sandbox_id)
process = sandbox.processes.get(saved_process_id)
```

## 执行

```python
exec(self, *args, stdout=StreamType.PIPE, stderr=StreamType.PIPE, timeout=None,
    workdir=None, env=None, secrets=None, text=True, bufsize=-1, pty=False,
    _pty_info=None, pty_info=None)
```

在沙箱中执行命令并返回 ContainerProcess 句柄。

参见[`ContainerProcess`](https://modal.com/docs/sdk/py/latest/container_process#containerprocess)
文档以获取更多信息。

**参数**

<Parameter name="*args" type="str" description="Command and arguments to run inside the sandbox." />
<Parameter name="stdout" type="StreamType" defaultValue="StreamType.PIPE" description="Where to connect the process stdout stream." />
<Parameter name="stderr" type="StreamType" defaultValue="StreamType.PIPE" description="Where to connect the process stderr stream." />
<Parameter name="timeout" type="int | None" defaultValue="None" description="Optional timeout in seconds for the exec session." />
<Parameter name="workdir" type="str | None" defaultValue="None" description="Working directory for the command; must be absolute if set." />
<Parameter name="env" type="dict[str, str | None] | None" defaultValue="None" description="Environment variables to set during command execution." />
<Parameter name="secrets" type="Collection[_Secret] | None" defaultValue="None" description="Secrets to inject as environment variables during command execution." />
<Parameter name="text" type="bool" defaultValue="True" description="If True, decode streams as text; if False, yield bytes." />
<Parameter name="bufsize" type="Literal[-1, 1]" defaultValue="-1" description="Control line-buffered output. `⟦T161⟧⟦T162⟧⟦T163⟧⟦T164⟧⟦T165⟧` is True)." />
<Parameter name="pty" type="bool" defaultValue="False" description="Enable a PTY for the command. When enabled, all output (stdout and stderr from the process) is multiplexed into stdout, and the stderr stream is effectively empty." />
<Parameter name="_pty_info" type="api_pb2.PTYInfo | None" defaultValue="None" description="*DEPRECATED* Use ⟦T166⟧ instead. ⟦T167⟧ will override ⟦T168⟧." />
<Parameter name="pty_info" type="api_pb2.PTYInfo | None" defaultValue="None" description="*DEPRECATED* Use ⟦T169⟧ instead. ⟦T170⟧ will override ⟦T171⟧." />

**退货**

运行命令的 `ContainerProcess` 句柄（文本或字节取决于 `text`）。

**使用**

```python fixture:sandbox
process = sandbox.exec("bash", "-c", "for i in $(seq 1 3); do echo foo $i; sleep 0.1; done")
for line in process.stdout:
    print(line)
```

## 活动

```python
events: SandboxEvents
```

用于在沙箱中获取 exec、TCP 和 HTTP 活动的命名空间。

### events.fetch

```python
fetch(self, *, since=None, until=None, event_type=None, event_state=None)
```
获取某个时间范围内的沙箱事件，最早的事件在前。

每个结果都反映了事件在获取时的最新已知状态。
最近发生的事件可能还没有出现。

事件对应于命令执行、HTTP 请求或 TCP 连接。
Exec 事件仅捕获传递给 `.exec(...)` 的第一个命令。 HTTP 路径不包括查询字符串。

**参数**

<Parameter name="since" type="datetime | None" defaultValue="None" description="Start date to fetch events from, inclusive. Must be in UTC or timezone-naive, which is interpreted as local time. Defaults to when the Sandbox was created." />
<Parameter name="until" type="datetime | None" defaultValue="None" description="Defaults to current date if None. Must be in UTC or timezone-naive, which is interpreted as local time." />
<Parameter name="event_type" type="Literal[&quot;exec&quot;, &quot;tcp&quot;, &quot;http&quot;] | None" defaultValue="None" description="Filter to ⟦T175⟧, ⟦T176⟧, or ⟦T177⟧. If None, include all types." />
<Parameter name="event_state" type="Literal[&quot;in_progress&quot;, &quot;completed&quot;] | None" defaultValue="None" description="Filter to ⟦T178⟧ or ⟦T179⟧. By default, include both." />

**使用**

```python notest
from datetime import UTC, datetime, timedelta

sb = modal.Sandbox.from_id("sb-...")
for event in sb.events.fetch(
    since=datetime.now(UTC) - timedelta(hours=1),
    event_type="exec",
    event_state="completed",
):
    if event.type == "exec":
        print(event.command, event.exit_code)
```

### events.tail

```python
tail(self, count=100, *, event_type=None, event_state=None)
```

获取最多 `count` 的最新匹配沙盒事件，最旧的在前。

**参数**

<Parameter name="count" type="int" defaultValue="100" description="Maximum number of events to return, between 1 and 1,000." />
<Parameter name="event_type" type="Literal[&quot;exec&quot;, &quot;tcp&quot;, &quot;http&quot;] | None" defaultValue="None" description="Filter to ⟦T181⟧, ⟦T182⟧, or ⟦T183⟧. If None, include all types." />
<Parameter name="event_state" type="Literal[&quot;in_progress&quot;, &quot;completed&quot;] | None" defaultValue="None" description="Filter to ⟦T184⟧ or ⟦T185⟧. By default, include both." />

**使用**

```python notest
sb = modal.Sandbox.from_id("sb-...")
for event in sb.events.tail(10, event_type="http"):
    if event.type == "http":
        print(event.method, event.path, event.status_code)
```

## 文件系统

```python
filesystem: SandboxFilesystem
```沙箱文件系统 API 的命名空间。

### filesystem.copy\_from\_local

```python
copy_from_local(self, local_path, remote_path)
```

将本地文件复制到沙箱中。

`remote_path` 必须是沙盒中文件的绝对路径。
如果需要，会创建 `remote_path` 的父目录。
如果远程文件已存在，则将其覆盖。

**参数**

<Parameter name="local_path" type="str | os.PathLike" description="Path to the file on the local machine." />
<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />

**加薪**

* `SandboxFilesystemNotADirectoryError`：`remote_path`的父路径组件不是目录。
* `SandboxFilesystemIsADirectoryError`: `remote_path` 指向一个目录。
* `SandboxFilesystemPermissionError`：沙箱中的写入权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。
* `FileNotFoundError`: `local_path` 不存在。
* `IsADirectoryError`: `local_path` 是一个目录。
* `PermissionError`：不允许阅读`local_path`。

**使用**

```python fixture:sandbox fixture:tmpdir
import tempfile
from pathlib import Path

local_path = Path(tempfile.mktemp())
local_path.write_text("Hello, world!\n")
sandbox.filesystem.copy_from_local(local_path, "/tmp/hello.txt")
```

### filesystem.copy\_to\_local

```python
copy_to_local(self, remote_path, local_path)
```

将文件从沙盒复制到本地路径。

`remote_path` 必须是沙箱中文件的绝对路径。
如果需要，会创建 `local_path` 的父目录。
如果本地文件已存在，则覆盖该文件。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />
<Parameter name="local_path" type="str | os.PathLike" description="Path to the file on the local machine." />

**加薪**

* `SandboxFilesystemNotFoundError`: 远程路径不存在。
* `SandboxFilesystemIsADirectoryError`：远程路径指向一个目录。
* `SandboxFilesystemFileTooLargeError`：文件超出读取大小限制。
* `SandboxFilesystemPermissionError`：沙箱中的读取权限被拒绝。* `SandboxFilesystemError`：命令因任何其他原因失败。
* `IsADirectoryError`: `local_path` points to a directory.
* `NotADirectoryError`：`local_path` 父级的组件不是目录。
* `PermissionError`：不允许写入`local_path`。

**使用**

```python fixture:sandbox fixture:tmpdir
sandbox.filesystem.write_text("Hello, world!\n", "/tmp/hello.txt")
sandbox.filesystem.copy_to_local("/tmp/hello.txt", "/tmp/local-hello.txt")
```

### filesystem.list\_files

```python
list_files(self, remote_path)
```

列出 Sandbox 目录中的文件和目录。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path to the directory in the Sandbox." />

**退货**

描述每个条目的 `FileInfo` 对象列表。

**加薪**

* `SandboxFilesystemNotFoundError`: 路径不存在。
* `SandboxFilesystemNotADirectoryError`：路径不是目录。
* `SandboxFilesystemPermissionError`：读取权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
entries = sandbox.filesystem.list_files("/tmp")
for entry in entries:
    print(entry.name, entry.type, entry.size)
```

### 文件系统.make\_directory

```python
make_directory(self, remote_path, *, create_parents=True)
```
在沙箱中创建一个新目录。

`remote_path` 必须是沙盒中的绝对路径。

当`create_parents`为`True`（默认）时，将创建任何缺失的父目录，并且调用
幂等（如果目录已存在，则静默成功）。当`create_parents`为`False`时，
直接父目录必须已存在，并且路径不得已存在。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path of the directory to create in the Sandbox." />
<Parameter name="create_parents" type="bool" defaultValue="True" description="When `⟦T223⟧`, create missing parents and succeed if the directory already exists." />

**加薪**

* `SandboxFilesystemNotFoundError`：父目录不存在，`create_parents`为假。
* `SandboxFilesystemPathAlreadyExistsError`: 路径已存在。
* `SandboxFilesystemNotADirectoryError`：路径组件不是目录。
* `SandboxFilesystemPermissionError`：不允许创建。* `InvalidError`：安装座不支持该操作。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.make_directory("/tmp/a/b/c")
```

### 文件系统.read\_bytes

```python
read_bytes(self, remote_path)
```

从沙盒中读取文件并以字节形式返回其内容。

`remote_path` 必须是沙盒中文件的绝对路径。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />

**退货**

从文件中读取的原始字节。

**加薪**

* `SandboxFilesystemNotFoundError`: 路径不存在。
* `SandboxFilesystemIsADirectoryError`：路径指向一个目录。
* `SandboxFilesystemFileTooLargeError`：文件超出读取大小限制。
* `SandboxFilesystemPermissionError`：读取权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.write_bytes(b"Hello, world!\n", "/tmp/hello.bin")
contents = sandbox.filesystem.read_bytes("/tmp/hello.bin")
print(contents.decode("utf-8"))
```
### 文件系统.read\_text

```python
read_text(self, remote_path)
```

从沙盒中读取文件并将其内容作为 UTF-8 字符串返回。

`remote_path` 必须是沙盒中文件的绝对路径。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />

**退货**

文件内容解码为 UTF-8。

**加薪**

* `SandboxFilesystemNotFoundError`: 路径不存在。
* `SandboxFilesystemIsADirectoryError`：路径指向一个目录。
* `SandboxFilesystemFileTooLargeError`：文件超出读取大小限制。
* `SandboxFilesystemPermissionError`：读取权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.write_text("Hello, world!\n", "/tmp/hello.txt")
contents = sandbox.filesystem.read_text("/tmp/hello.txt")
print(contents)
```

### 文件系统.删除

```python
remove(self, remote_path, *, recursive=False)
```

删除沙箱中的文件或目录。当`remote_path`是目录且`recursive`是`False`时（
默认），仅当它为空时才将其删除。当`recursive`为`True`时，
删除该目录及其所有内容。

并非所有安装都支持递归目录删除。
特别是`CloudBucketMount`不支持。安
在这种情况下，`InvalidError` 会被引发。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />
<Parameter name="recursive" type="bool" defaultValue="False" description="When `⟦T250⟧`, remove the directory and all its contents." />

**加薪**

* `SandboxFilesystemNotFoundError`: 远程路径不存在。
* `SandboxFilesystemDirectoryNotEmptyError`: `recursive` 为 `False` 并且目录不为空。
* `SandboxFilesystemPermissionError`：沙箱中的读取权限被拒绝。
* `InvalidError`：安装座不支持该操作。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

要删除文件：

```python fixture:sandbox
sandbox.filesystem.write_bytes(b"Hello, world!\n", "/tmp/hello.bin")
sandbox.filesystem.remove("/tmp/hello.bin")
```
要删除目录及其所有内容：

```python fixture:sandbox
sandbox.filesystem.make_directory("/tmp/mydir/subdir")
sandbox.filesystem.remove("/tmp/mydir", recursive=True)
```

### 文件系统.stat

```python
stat(self, remote_path)
```

返回沙箱中单个文件、目录或符号链接的元数据。

`remote_path` 必须是沙盒中的绝对路径。如果 `remote_path` 是符号链接，则返回
`FileInfo` 对象描述符号链接，而不是它指向的目标。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path in the Sandbox." />

**退货**

描述路径的 `FileInfo` 对象。

**加薪**

* `SandboxFilesystemNotFoundError`: 路径不存在。
* `SandboxFilesystemNotADirectoryError`：路径的非叶组件不是目录。
* `SandboxFilesystemPermissionError`：路径的某个组件不可搜索。* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.write_text("Hello, world!\n", "/tmp/hello.txt")
info = sandbox.filesystem.stat("/tmp/hello.txt")
print(info.size, info.permissions, info.modified_time)
```

### 文件系统.watch

```python
watch(self, remote_path, *, filter=None, recursive=False, timeout=None)
```

观察沙盒中的路径以了解文件系统更改。

`remote_path` 必须是沙盒中的绝对路径。如果它指向
对于某个文件，会报告该文件的事件。如果它指向一个
目录，报告直接位于其中的条目的事件。套装
`recursive=True` 还接收所有嵌套子目录的事件。
如果 `remote_path` 是符号链接，则跟随它并进行事件引用
已解析目标下的路径。

**参数**

<Parameter name="remote_path" type="str" description="Absolute path in the Sandbox to watch." />
<Parameter name="filter" type="Optional[list[FileWatchEventType]]" defaultValue="None" description="Restrict the kinds of events emitted to those included in the list. The default `⟦T269⟧` permits all event types." />
<Parameter name="recursive" type="bool" defaultValue="False" description="When `⟦T270⟧`, also report events for all nested subdirectories." />
<Parameter name="timeout" type="Optional[int]" defaultValue="None" description="Number of seconds to watch for. `⟦T271⟧` means watch indefinitely." />

**产量**

`FileWatchEvent` 对象发生变化，直到 `timeout` 秒
elapse，迭代器关闭，或者沙箱终止。当`timeout`
经过后，迭代器停止而不引发异常。

**加薪**

* `SandboxFilesystemNotFoundError`: `remote_path` 不存在。
* `SandboxFilesystemPermissionError`：手表访问被拒绝。
* `InvalidError`：`remote_path`处的文件系统不支持观看。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python notest
for event in sandbox.filesystem.watch(
    "/tmp/foo",
    recursive=True,
    filter=[FileWatchEventType.Create],
    timeout=60,
):
    if any(p.endswith(".done") for p in event.paths):
        break
```

### filesystem.write\_bytes

```python
write_bytes(self, data, remote_path)
```

将二进制内容写入沙箱中的文件。

`remote_path` 必须是沙盒中文件的绝对路径。
如果需要，会创建 `remote_path` 的父目录。
如果远程文件已存在，则将其覆盖。**参数**

<Parameter name="data" type="bytes | bytearray | memoryview" description="Bytes to write." />
<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />

**加薪**

* `TypeError`：`data` 不是类似字节的。
* `SandboxFilesystemNotADirectoryError`：父路径组件不是目录。
* `SandboxFilesystemIsADirectoryError`: `remote_path` 指向一个目录。
* `SandboxFilesystemPermissionError`: 写权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.write_bytes(b"Hello, world!\n", "/tmp/hello.bin")
```

### filesystem.write\_text

```python
write_text(self, data, remote_path)
```

将 UTF-8 文本写入沙箱中的文件。

`remote_path` 必须是沙盒中文件的绝对路径。
如果需要，会创建 `remote_path` 的父目录。
如果远程文件已存在，则将其覆盖。

**参数**

<Parameter name="data" type="str" description="Text to write (encoded as UTF-8)." />
<Parameter name="remote_path" type="str" description="Absolute path to the file in the Sandbox." />

**加薪**

* `TypeError`: `data` 不是字符串。
* `SandboxFilesystemNotADirectoryError`：父路径组件不是目录。
* `SandboxFilesystemIsADirectoryError`: `remote_path` 指向一个目录。
* `SandboxFilesystemPermissionError`: 写权限被拒绝。
* `SandboxFilesystemError`：命令因任何其他原因失败。

**使用**

```python fixture:sandbox
sandbox.filesystem.write_text("Hello, world!\n", "/tmp/hello.txt")
```

## 标准输出

```python
stdout(self)
```

[`StreamReader`](https://modal.com/docs/sdk/py/latest/io_streams#streamreader)
对于沙箱的标准输出流。

**退货**

沙箱标准输出的流读取器。

## 标准错误

```python
stderr(self)
```

[`StreamReader`](https://modal.com/docs/sdk/py/latest/io_streams#streamreader)
对于沙盒的 stderr 流。

**退货**

沙箱 stderr 的流读取器。

## 标准输入

```python
stdin(self)
```

[`StreamWriter`](https://modal.com/docs/sdk/py/latest/io_streams#streamwriter)
对于沙箱的标准输入流。

**退货**

沙盒标准输入的流编写器。

## 返回码

```python
returncode(self)
```如果沙箱进程已完成运行，则返回代码，否则`None`。

**退货**

沙箱进程完成时退出代码，否则无。

## 列表

```python
list(*, app_id=None, tags=None, client=None)
```

列出当前环境或应用程序 ID（如果指定）的所有沙箱。如果指定了标签，则仅
返回至少具有这些标签的沙箱。

**参数**

<Parameter name="app_id" type="str | None" defaultValue="None" description="If set, restrict results to sandboxes under this app ID." />
<Parameter name="tags" type="dict[str, str] | None" defaultValue="None" description="If set, only sandboxes containing at least these tags are returned." />
<Parameter name="client" type="_Client | None" defaultValue="None" description="Modal client to use for listing; defaults to ⟦T303⟧ when omitted." />

**退货**

一个异步生成器，生成 `Sandbox` 对象。

## 日志

```python
logs: SandboxLogsManager
```

`Sandbox` 入口点的访问日志。

对于沙箱终止后检查日志很有用。
使用[`fetch()`](#logsfetch)
从 UTC 时间范围读取日志，[`tail()`](#logstail)
读取最新的日志。

请注意，沙箱中执行命令的日志（通过`exec()`）不包含在
入口点日志。

**另见**

* [`modal app logs`](https://modal.com/docs/cli/latest/app#modal-app-logs):
  CLI 访问应用程序的日志。

### 日志.fetch

```python
fetch(self, *, since, until=None, source=None, search_text="")
```

获取与日期范围和过滤器相对应的沙箱日志。

**参数**

<Parameter name="since" type="datetime" description="Start date to fetch logs from. Must be in UTC or timezone-naive, which is interpreted as local time." />
<Parameter name="until" type="datetime | None" defaultValue="None" description="Defaults to current date if None. Must be in UTC or timezone-naive, which is interpreted as local time." />
<Parameter name="source" type="LogSource | None" defaultValue="None" description="Filter by source: &#x27;stdout&#x27;, &#x27;stderr&#x27;, or &#x27;system&#x27;." />
<Parameter name="search_text" type="str" defaultValue="&quot;&quot;" description="Filter by search text." />

**产量**

`LogEntry` 按时间顺序排列的对象。

**使用**

```python notest
sandbox = modal.Sandbox.from_name("my-app", "sandbox")

for entry in sandbox.logs.fetch(
    since=datetime.now() - timedelta(minutes=25),
    source="stdout",
):
    print(entry.message, end="")
```

### 日志.tail

```python
tail(self, entries=100, *, source=None)
```

获取最新的沙箱日志。

**参数**

<Parameter name="entries" type="int" defaultValue="100" description="The number of log entries to return." />
<Parameter name="source" type="LogSource | None" defaultValue="None" description="Filter by source: &#x27;stdout&#x27;, &#x27;stderr&#x27;, or &#x27;system&#x27;." />

**产量**

`LogEntry` 按时间顺序排列的对象。