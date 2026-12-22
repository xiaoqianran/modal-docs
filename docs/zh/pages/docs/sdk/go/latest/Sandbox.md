<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱

Sandbox代表一个Modal Sandbox，可以运行命令并管理
远程进程的输入/输出流。

```go
type Sandbox struct {
	SandboxID            string
	Stdin                io.WriteCloser
	Stdout               io.ReadCloser
	Stderr               io.ReadCloser
	Filesystem           *SandboxFilesystem  // Filesystem provides high-level filesystem operations for this Sandbox.
	ExperimentalSidecars SidecarService      // ExperimentalSidecars provides operations on Sandbox Sidecar containers. EXPERIMENTAL: the API is subject to change.
	Processes            ProcessService      // Processes provides access to processes started with [Sandbox.Exec].
	Logs                 *SandboxLogsManager // Logs provides access to entrypoint logs emitted by this Sandbox.
	Events               *SandboxEvents      // Events provides access to exec, TCP, and HTTP activity in this Sandbox.
}
```

## 创建

*通过`client.Sandboxes`访问*

```go
Create(ctx context.Context, app *App, image *Image, params *SandboxCreateParams) (*Sandbox, error)
```

创建使用指定的图像和选项在应用程序中创建一个新的沙箱。

**参数** (`SandboxCreateParams`)

SandboxCreateParams 是用于创建模态沙箱的选项。

* `CPU` (`float64`)：部分物理核心中的 CPU 请求。模态沙箱支持超出 CPU 请求的突发，因此大多数用户不需要指定请求。
* `CPULimit` (`float64`)：分数物理 CPU 核心的硬限制。零意味着没有限制。* `MemoryMiB` (`int`)：MiB 中的内存请求。模态沙箱支持超出内存请求的突发，因此大多数用户不需要指定请求。
* `MemoryLimitMiB` (`int`)：MiB 中的硬内存限制。零意味着没有限制。
* `Runtime` (`SandboxRuntime`)：沙箱执行的运行时，或取消设置以让模态选择。
* `GPU` (`string`)：沙盒的 GPU 预留（例如“A100”、“T4:2”、“A100-80GB:4”）。
* `GPUs` (`[]string`)：按优先顺序为沙箱保留 GPU。不能与 GPU 一起使用。
* `Timeout` (`time.Duration`)：沙箱的最长生命周期。默认为 5 分钟。如果您通过零，您将获得默认的 5 分钟。
* `IdleTimeout` (`time.Duration`)：沙箱在终止之前可以空闲的时间。
* `Workdir` (`string`)：沙盒的工作目录。
* `Command` (`[]string`)：启动时在沙盒中运行的命令。
* `Env` (`map[string]string`): 在沙盒中设置的环境变量。
* `Secrets` (`[]*Secret`)：作为环境变量注入沙箱的秘密。
* `Volumes` (`map[string]*Volume`)：卷的挂载点。
* `CloudBucketMounts` (`map[string]*CloudBucketMount`)：云桶挂载点。
* `PTY` (`bool`)：为沙盒入口点命令启用 PTY。启用后，所有输出（进程中的 stdout 和 stderr）都会多路复用到 stdout，并且 stderr 流实际上为空。
* `EncryptedPorts` (`[]int`)：通过 TLS 加密隧道进入沙箱的加密端口列表。
* `H2Ports` (`[]int`)：使用 HTTP/2 隧道进入沙箱的加密端口列表。
* `UnencryptedPorts` (`[]int`)：无需加密即可隧道进入沙箱的端口列表。
* `BlockNetwork` (`bool`): 是否阻止沙箱的所有网络访问。
* `OutboundCIDRAllowlist` (`*Allowlist`): 允许沙箱访问的CIDR。非 nil 启用白名单模式； nil 表示开放访问。不能与 BlockNetwork 一起使用。已弃用：改为使用 OutboundPolicy 和 OutboundRouteIP。 OutboundCIDRAllowlist 将在未来版本中删除。
* `OutboundDomainAllowlist` (`*Allowlist`): 允许沙箱访问的域名（支持通配符前缀，如\*.example.com）。非 nil 启用白名单模式； nil 表示开放访问。不能与 BlockNetwork 一起使用。已弃用：改为使用 OutboundPolicy 和 OutboundRouteTLS，或使用 OutboundRouteHTTPS 来实现 HTTPS 特定功能。 OutboundDomainAllowlist 将在未来版本中删除。
* `InboundCIDRAllowlist` (`[]string`)：允许入站连接到沙盒的 CIDR 列表（加密隧道和连接令牌）。如果为空，则允许所有 IP。
* `I6PN` (`bool`)：启用私有 IPv6 网络 (i6pn)，以便同一工作区中的沙箱可以通过其 i6pn.modal.local 地址相互访问。将组中的每个沙箱固定到同一特定区域。不能与 BlockNetwork 一起使用。
* `Cloud` (`string`)：运行沙箱的云提供商。
* `Regions` (`[]string`)：运行沙箱的区域。
* `Verbose` (`bool`)：启用详细日志记录。
* `Proxy` (`*Proxy`)：引用在此沙箱前面使用的模态代理。
* `ReadinessProbe` (`*Probe`)：用于确定沙盒何时准备就绪的探针。如果未配置，沙箱在启动时就已准备就绪。
* `Name` (`string`)：沙箱的可选名称。在应用程序中是独一无二的。
* `Tags` (`map[string]string`)：附加到沙箱的标签。可通过 SandboxList 进行过滤。
* `ExperimentalOptions` (`map[string]any`)：实验选项。将“enable\_exit\_snapshot”设置为 true 可在沙箱退出时捕获文件系统快照，并可使用 Sandbox.ExperimentalGetExitSnapshot 进行检索。
* `CustomDomain` (`string`): 如果非空，则到此沙箱的连接将是此域的子域而不是默认的。这需要 Modal 事先手动设置，并且仅适用于企业客户。
* `IncludeOidcIdentityToken` (`bool`)：如果为 true，沙箱将收到一个 MODAL\_IDENTITY\_TOKEN env var，用于基于 OIDC 的身份验证（例如到 AWS、GCP）。
* `ExperimentalEnableSnapshot` (`bool`): 启用内存快照。
* `ExperimentalPersistent` (`bool`)
* `ExperimentalOutboundPolicy` (`*ExperimentalOutboundPolicy`)：用于替换沙箱出站 HTTPS 请求中标头的配置。策略引用的机密在沙箱外部解析，并且对工作负载永远不可见。已弃用：将 OutboundPolicy 与设置 HeaderReplacements 的 OutboundRouteHTTPS 路由结合使用。 ExperimentalOutboundPolicy 将在 0.13.0 版本中删除。
* `OutboundPolicy` (`*OutboundPolicy`)：基于路由的出网策略。 Nil 允许所有出站流量。不能与 BlockNetwork、OutboundCIDRAllowlist、OutboundDomainAllowlist 或 ExperimentalOutboundPolicy 一起使用。稍后可以替换为 Sandbox.SetOutboundPolicy。

## 来自ID

*通过`client.Sandboxes`访问*

```go
FromID(ctx context.Context, sandboxID string, params *SandboxFromIDParams) (*Sandbox, error)
```

FromID 根据先前创建的沙箱的沙箱 ID 构造一个沙箱句柄，由 `sandbox.SandboxID` 检索

**参数** (`SandboxFromIDParams`)

SandboxFromIDParams 是 SandboxService.FromID 的选项。

*没有可配置选项。*

## 来自姓名

*通过`client.Sandboxes`访问*

```go
FromName(ctx context.Context, appName, name string, params *SandboxFromNameParams) (*Sandbox, error)
```

FromName 从已部署的应用程序中按名称获取正在运行的沙箱。

如果未找到具有给定名称的正在运行的沙箱，则引发 NotFoundError，
除非设置了 IncludeTermminate，在这种情况下，最近创建的
即使沙箱已终止，也会返回具有该名称的沙箱。
沙箱的名称是传递给 `App.CreateSandbox` 的 `Name` 参数。

**参数** (`SandboxFromNameParams`)

SandboxFromNameParams 是用于按名称查找已部署的 Sandbox 对象的选项。

* `Environment` (`string`)
* `IncludeTerminated` (`bool`): 如果 IncludeTermminate 设置为 true 并且当前没有同名的 Sandbox 正在运行，则将返回最近终止的 Sandbox。

## 快照实验

*通过`client.Sandboxes`访问*

```go
ExperimentalFromSnapshot(ctx context.Context, snapshot *SandboxSnapshot, params *SandboxExperimentalFromSnapshotParams) (*Sandbox, error)
```

ExperimentalFromSnapshot 从内存快照恢复沙箱。恢复的目标是从中获取快照的同一后端。一个V1
快照恢复为 V1 沙箱，V2 快照恢复为 V2 沙箱。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalFromSnapshotParams`)

SandboxExperimentalFromSnapshotParams 是 SandboxService.ExperimentalFromSnapshot 的选项。

* `Name` (`*string`)：恢复的沙箱的名称。 Nil 重用原始沙箱的名称，指向空字符串的指针使其未命名，指向非空字符串的指针将覆盖它。

## 列表

*通过`client.Sandboxes`访问*

```go
List(ctx context.Context, params *SandboxListParams) (iter.Seq2[*Sandbox, error], error)
```

列表列出了当前环境（或提供的应用程序 ID）的沙箱，可以选择按标签进行过滤。

**参数** (`SandboxListParams`)
SandboxListParams 是列出沙箱的选项。

* `AppID` (`string`): 按App ID过滤
* `Tags` (`map[string]string`)：仅包含具有所有这些标签的沙箱
* `Environment` (`string`): 覆盖此请求的环境

## 创建连接令牌

```go
CreateConnectToken(ctx context.Context, params *SandboxCreateConnectTokenParams) (*SandboxCreateConnectCredentials, error)
```

CreateConnectToken 创建一个用于与沙箱建立 HTTP 连接的令牌。

**参数** (`SandboxCreateConnectTokenParams`)

SandboxCreateConnectTokenParams 是 CreateConnectToken 的可选参数。

* `UserMetadata` (`string`)：可选的用户提供的元数据字符串，在将请求转发到沙箱时将由代理添加到标头中。
* `Port` (`int`)：使用此令牌时请求路由到的容器端口。默认为 8080。

## 分离

```go
Detach() error
```

Detach 断开与正在运行的沙箱的连接

它不会阻塞或中断正在进行的读取或调用。连接资源
一旦这些操作完成，就会立即关闭。

## 执行

```go
Exec(ctx context.Context, command []string, params *SandboxExecParams) (*ContainerProcess, error)
```

Exec 在沙箱中运行命令并返回进程句柄。

**参数** (`SandboxExecParams`)

SandboxExecParams 定义在沙箱中执行命令的选项。

* `Stdout` (`StdioBehavior`): Stdout 定义是否通过管道传输或忽略标准输出。
* `Stderr` (`StdioBehavior`): Stderr 定义是管道还是忽略标准错误。
* `Workdir` (`string`): Workdir 是运行命令的工作目录。
* `Timeout` (`time.Duration`): Timeout是命令执行的超时时间。默认为 0（无超时）。
* `Env` (`map[string]string`): 为命令设置的环境变量。
* `Secrets` (`[]*Secret`)：作为命令的环境变量注入的秘密。
* `PTY` (`bool`): PTY 定义是否为命令启用 PTY。启用后，所有输出（进程中的 stdout 和 stderr）都会多路复用到 stdout，并且 stderr 流实际上为空。

## 实验GetExitSnapshot

```go
ExperimentalGetExitSnapshot(ctx context.Context, params *SandboxExperimentalGetExitSnapshotParams) (*Image, error)
```

ExperimentalGetExitSnapshot 获取退出文件系统快照图像。

当沙箱退出时，退出快照会捕获沙箱文件系统，
它的入口点是否优雅地、突然地结束，或者停止
沙箱。终止。生成的图像可以传递到
SandboxService.Create 从保存的文件系统启动一个新的沙箱。

退出快照是可选的：沙箱必须是使用以下命令创建的
SandboxCreateParams.ExperimentalOptions 包含
“启用\_退出\_快照”：true。在没有创建的沙箱上调用它
该选项返回 InvalidError。

如果超时为负数，或者退出快照为负数，则返回 InvalidError
创建沙箱时未启用。
如果在快照到达之前超时已过，则返回 TimeoutError
终端状态。当快照仍处于挂起状态时，这包括超时 0。
如果快照操作完成但失败，则返回 SnapshotCreationError。
再次轮询不会产生图像；文件系统状态消失了。
如果沙箱不存在，则返回 NotFoundError。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalGetExitSnapshotParams`)

SandboxExperimentalGetExitSnapshotParams 是 Sandbox.ExperimentalGetExitSnapshot 的选项。

* `Timeout` (`*time.Duration`)：超时是等待的总时间，分布在每次最多 exitSnapshotLongPollTimeout 的重复长轮询中。 nil（默认值）等待快照达到最终状态。 0 立即执行检查，无需等待。

## 实验暂停

```go
ExperimentalPause(ctx context.Context, params *SandboxExperimentalPauseParams) error
```

ExperimentalPause 保存沙盒的状态并停止其当前会话。

仅支持持久沙箱，其创建方式为
ExperimentalPersistent 设置为 true。如果沙箱已经暂停，则此
方法没有效果。
运行 exec 命令最多需要沙箱的排出\_超时\_秒才能完成。
调用 ExperimentalResume 恢复暂停的沙箱。

默认情况下，当接受暂停请求时返回。设置参数。等待
等到正在暂停的会话完全停止。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalPauseParams`)

SandboxExperimentalPauseParams 是 Sandbox.ExperimentalPause 的选项。

* `Wait` (`bool`): 等待会话停止后再返回。默认为 false。

## 实验简历

```go
ExperimentalResume(ctx context.Context, params *SandboxExperimentalResumeParams) error
```

ExperimentalResume 从保存的状态恢复暂停的沙箱。

仅支持实验性持久沙箱。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalResumeParams`)

SandboxExperimentalResumeParams 是 Sandbox.ExperimentalResume 的选项。

*没有可配置选项。*

## 实验集名称

```go
ExperimentalSetName(ctx context.Context, name string, params *SandboxExperimentalSetNameParams) error
```

ExperimentalSetName 为创建的正在运行的 V2 沙箱分配名称
没有一个。名称只能设置一次，并且只能在具有
从来没有过；之后可以使用 FromName 查找沙箱。
名称在应用程序内必须是唯一的。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalSetNameParams`)
SandboxExperimentalSetNameParams 是 Sandbox.ExperimentalSetName 的选项。

*没有可配置选项。*

## 实验快照

```go
ExperimentalSnapshot(ctx context.Context, params *SandboxExperimentalSnapshotParams) (*SandboxSnapshot, error)
```

ExperimentalSnapshot 对 Sandbox 的文件系统和内存进行快照。

返回一个 SandboxSnapshot，可以使用以下命令将其恢复到新的 Sandbox 中
SandboxService.ExperimentalFromSnapshot。沙盒必须已创建
设置 SandboxCreateParams.ExperimentalEnableSnapshot。

实验性：API 可能会发生变化。

**参数** (`SandboxExperimentalSnapshotParams`)

SandboxExperimentalSnapshotParams 是 Sandbox.ExperimentalSnapshot 的选项。

*没有可配置选项。*

## 实验更新出站策略

```go
ExperimentalUpdateOutboundPolicy(ctx context.Context, policy *ExperimentalOutboundPolicy) error
```

ExperimentalUpdateOutboundPolicy 替换正在运行的沙箱的出站策略。

新策略取代沙盒上所有现有策略配置；
制定一项政策，包括您想要保留的任何现有规则。

只有使用 ExperimentalOutboundPolicy 创建的沙箱才能以这种方式更新。
一旦设置了沙盒的出站策略，它也会失败
Sandbox.SetOutboundPolicy。

已弃用：改用 Sandbox.SetOutboundPolicy。 ExperimentalUpdateOutboundPolicy 将在版本 0.13.0 中删除。

## 获取标签

```go
GetTags(ctx context.Context, params *SandboxGetTagsParams) (map[string]string, error)
```
GetTags 从服务器获取当前附加到此沙箱的任何标签（键值对）。

**参数** (`SandboxGetTagsParams`)

SandboxGetTagsParams 是 Sandbox.GetTags 的选项。

*没有可配置选项。*

## 挂载图像

```go
MountImage(ctx context.Context, path string, image *Image, params *SandboxMountImageParams) error
```

MountImage 在沙箱文件系统中的路径上安装图像。

如果 image 为零，则安装一个空目录。

**参数** (`SandboxMountImageParams`)

SandboxMountImageParams 是 Sandbox.MountImage 的选项。

* `EncryptionKey` (`[]byte`)：EncryptionKey 是客户提供的用于解密图像的加密密钥。使用加密快照的相同密钥。
* `ExperimentalEncryptionKey` (`[]byte`)：已弃用：改用 EncryptionKey。

## 民意调查

```go
Poll(ctx context.Context, params *SandboxPollParams) (*int, error)
```

轮询检查沙盒是否已完成运行。
如果沙箱仍在运行，则返回 nil，否则返回退出代码。

**参数** (`SandboxPollParams`)

SandboxPollParams 是 Sandbox.Poll 的选项。

*没有可配置选项。*

## 重新加载卷

```go
ReloadVolumes(ctx context.Context, params *SandboxReloadVolumesParams) error
```

ReloadVolumes 重新加载沙箱中安装的所有卷。

阻塞直到重新加载完成，或者在超时时返回 TimeoutError （
重新加载仍可能在后台完成）。

**参数** (`SandboxReloadVolumesParams`)

SandboxReloadVolumesParams 是 Sandbox.ReloadVolumes 的选项。
* `Timeout` (`time.Duration`)：超时限制调用等待的时间。默认为 55 秒。

## 设置出站策略

```go
SetOutboundPolicy(ctx context.Context, policy *OutboundPolicy) error
```

SetOutboundPolicy 替换正在运行的沙箱的出站策略。

新策略取代了沙盒的整个出站网络配置：
创建或最后设置的 OutboundPolicy、其 OutboundCIDRAllowlist
和 OutboundDomainAllowlist 及其 ExperimentalOutboundPolicy。的
InboundCIDRAllowlist 未更改。建立了新的联系
政策不允许被终止。

在创建沙盒时，AllowTLSDecryption 已修复，因此新策略
必须保留它：如果沙箱是使用 OutboundPolicy 创建的，则为 true
允许 TLS 解密或使用 ExperimentalOutboundPolicy, false
否则。

使用 BlockNetwork 创建的沙箱失败。一旦沙箱出站
策略是这样设置的，其出站允许列表和实验性出站
策略无法再更新，也无法再进行内存快照。

如果沙盒仍在启动，则会等待大约一分钟。一个
已完成的沙盒无法更新。更新频率有限
沙盒。

## 设置标签

```go
SetTags(ctx context.Context, tags map[string]string, params *SandboxSetTagsParams) error
```
SetTags 在沙盒上设置键值标签。标签可用于过滤 SandboxList 中的结果。

标签只能在沙箱运行时设置。一旦沙盒终止，它的标签
仍然可以使用 GetTags 读取，但不能再更改。

**参数** (`SandboxSetTagsParams`)

SandboxSetTagsParams 是 Sandbox.SetTags 的选项。

*没有可配置选项。*

## 快照目录

```go
SnapshotDirectory(ctx context.Context, path string, params *SandboxSnapshotDirectoryParams) (*Image, error)
```

SnapshotDirectory 从正在运行的沙箱中的目录创建快照并创建新映像。

如果 params 为零，则生成的图像将作为硬图像保留 30 天
截止时间是从创建开始测量的，并且调用有 55 秒的超时时间。
有关两者的控制，请参阅`SandboxSnapshotDirectoryParams`。

**参数** (`SandboxSnapshotDirectoryParams`)

SandboxSnapshotDirectoryParams 配置 `Sandbox.SnapshotDirectory` 调用。

* `Timeout` (`time.Duration`)：超时是快照调用的总体预算。零表示默认值（55 秒）。如果在快照完成之前超时，则会返回 TimeoutError。
* `TTL` (`time.Duration`)：TTL 是生成图像的生命周期。零（或省略）表示使用默认的 30 天，作为从创建开始测量的硬截止时间。正值设置自定义生命周期；亚秒值被拒绝。通过`NoExpiryTTL`可无限期保留图像。参见`NoExpiryTTL`。
* `EncryptionKey` (`[]byte`)：EncryptionKey 是客户提供的加密密钥，用于加密生成的快照。安装映像时需要相同的密钥。 Modal 不保留密钥。
* `ExperimentalEncryptionKey` (`[]byte`)：已弃用：改用 EncryptionKey。

## 快照文件系统

```go
SnapshotFilesystem(ctx context.Context, params *SandboxSnapshotFilesystemParams) (*Image, error)
```

SnapshotFilesystem 拍摄沙盒文件系统的快照。
返回一个 Image 对象，该对象可用于生成具有相同文件系统的新 Sandbox。

如果 params 为零，则生成的图像将作为硬图像保留 30 天
截止时间是从创建开始测量的，并且调用有 55 秒的超时时间。
有关两者的控制，请参阅`SandboxSnapshotFilesystemParams`。

**参数** (`SandboxSnapshotFilesystemParams`)

SandboxSnapshotFilesystemParams 配置 `Sandbox.SnapshotFilesystem` 调用。

* `Timeout` (`time.Duration`)：超时是快照调用的总体预算。零表示默认值（55 秒）。如果在快照完成之前超时，则会返回 TimeoutError。
* `TTL` (`time.Duration`)：TTL 是结果图像的生命周期。零（或省略）表示使用默认的 30 天，作为从创建开始测量的硬截止时间。正值设置自定义生命周期；亚秒值被拒绝。通过`NoExpiryTTL`无限期保留图像。参见`NoExpiryTTL`。

## 状态

```go
Status(ctx context.Context, params *SandboxStatusParams) (*SandboxStatus, error)
```

状态返回沙箱生命周期状态的快照。

首选返回的 SandboxStatus 上的谓词（IsRunning 和
TermatedWithError）用于生命周期决策。检查特定状态或
终止原因，比较 State 或 TerminationReason；他们拥有最亲近的
此版本的 SDK 可以识别的值。对于显示和记录，请使用
StateName 和 TerminationReasonName，保存报告的值。

Status可以在Detach之后调用。

**参数** (`SandboxStatusParams`)

SandboxStatusParams 是 Sandbox.Status 的选项。

*没有可配置选项。*

## 终止

```go
Terminate(ctx context.Context, params *SandboxTerminateParams) (int, error)
```

终止会停止沙箱。

**参数** (`SandboxTerminateParams`)

SandboxTerminateParams 是终止的选项。

* `Wait` (`bool`): Wait，为true时，将等待Sandbox终止并返回退出代码。

## 隧道

```go
Tunnels(ctx context.Context, timeout time.Duration, params *SandboxTunnelsParams) (map[int]*Tunnel, error)
```

隧道获取沙盒的隧道元数据。
如果超时后隧道不可用，则返回 SandboxTimeoutError。
返回由容器端口作为键控的隧道对象的映射。

**参数** (`SandboxTunnelsParams`)

SandboxTunnelsParams 是 Sandbox.Tunnels 的选项。

*没有可配置选项。*

## 卸载图像

```go
UnmountImage(ctx context.Context, path string, params *SandboxUnmountImageParams) error
```

UnmountImage 从 Sandbox 文件系统中的路径中删除映像挂载。

**参数** (`SandboxUnmountImageParams`)

SandboxUnmountImageParams 是 Sandbox.UnmountImage 的选项。

*没有可配置选项。*

## 更新网络策略

```go
UpdateNetworkPolicy(ctx context.Context, params *SandboxUpdateNetworkPolicyParams) error
```

UpdateNetworkPolicy 更新正在运行的沙箱的出站网络策略。

新策略不再允许的已建立连接将被终止。
一旦设置了沙盒的出站策略就会失败
Sandbox.SetOutboundPolicy。

已弃用：改用 Sandbox.SetOutboundPolicy。 UpdateNetworkPolicy 将在未来版本中删除。

**参数** (`SandboxUpdateNetworkPolicyParams`)

SandboxUpdateNetworkPolicyParams 是 Sandbox.UpdateNetworkPolicy 的选项。

每个维度都是独立的： nil *Allowlist 离开该维度
不变，而非零值取代它（空条目会阻止所有
出口；允许所有条目（例如“0.0.0.0/0”或“*”允许所有内容）。
目前，必须提供两个维度（底层传输不
尚不支持部分更新）。这一要求将在一段时间内放宽
未来的版本。

* `OutboundCIDRAllowlist` (`*Allowlist`)
* `OutboundDomainAllowlist` (`*Allowlist`)

## 等等

```go
Wait(ctx context.Context, params *SandboxWaitParams) (int, error)
```

Wait 阻塞，直到沙箱退出，并返回其退出代码。

**参数** (`SandboxWaitParams`)

SandboxWaitParams 是 Sandbox.Wait 的选项。

*没有可配置选项。*

## 等待准备就绪

```go
WaitUntilReady(ctx context.Context, timeout time.Duration, params *SandboxWaitUntilReadyParams) error
```

WaitUntilReady 会阻塞，直到沙箱准备就绪。
一旦探针通过，带有就绪探针的沙箱就准备好了；
没有沙箱的沙箱一旦启动就准备好了。

**参数** (`SandboxWaitUntilReadyParams`)

SandboxWaitUntilReadyParams 是 Sandbox.WaitUntilReady 的选项。

*没有可配置选项。*

## 沙箱.事件

事件提供对此沙箱中的 exec、TCP 和 HTTP 活动的访问。

### 获取

```go
Fetch(ctx context.Context, params *SandboxEventFetchParams) (iter.Seq2[SandboxEvent, error], error)
```

Fetch 获取某个时间范围内的沙盒事件，最早的事件在前。

每个结果都反映了事件在获取时的最新已知状态。
最近发生的事件可能还没有出现。 Exec 事件仅捕获第一个参数
传递到`Sandbox.Exec`。 HTTP 路径不包括查询字符串。

例如，要检查过去一小时内已完成的执行事件：

```go
since := time.Now().Add(-time.Hour)
events, err := sandbox.Events.Fetch(ctx, &modal.SandboxEventFetchParams{
    Since:      &since,
    EventType:  modal.SandboxEventTypeExec,
    EventState: modal.SandboxEventStateCompleted,
})
if err != nil {
    return err
}
for event, err := range events {
    if err != nil {
        return err
    }
    if exec, ok := event.(modal.SandboxExecEvent); ok && exec.ExitCode != nil {
        fmt.Println(exec.Command, *exec.ExitCode)
    }
}
```

**参数** (`SandboxEventFetchParams`)
* `Since` (`*time.Time`)：Since 包含在内，默认为创建沙箱时。
* `Until` (`*time.Time`): Until 是独占的，默认为当前时间。
* `EventType` (`SandboxEventType`)：EventType 按活动类型过滤。零值包括所有类型。
* `EventState` (`SandboxEventState`): EventState 按状态过滤。零值包括所有状态。

### 尾巴

```go
Tail(ctx context.Context, params *SandboxEventTailParams) (iter.Seq2[SandboxEvent, error], error)
```

Tail 获取最近匹配的沙盒事件的计数，最旧的事件
首先。它不跟随新事件。

例如，要检查最近 10 个 HTTP 事件：

```go
events, err := sandbox.Events.Tail(ctx, &modal.SandboxEventTailParams{
    Count:     10,
    EventType: modal.SandboxEventTypeHTTP,
})
if err != nil {
    return err
}
for event, err := range events {
    if err != nil {
        return err
    }
    if http, ok := event.(modal.SandboxHTTPEvent); ok && http.StatusCode != nil {
        fmt.Println(http.Method, http.Path, *http.StatusCode)
    }
}
```

**参数** (`SandboxEventTailParams`)* `Count` (`int`)：Count 是要返回的最大事件数（最多 1,000）。默认为 100。
* `EventType` (`SandboxEventType`)：EventType 按活动类型过滤。零值包括所有类型。
* `EventState` (`SandboxEventState`): EventState 按状态过滤。零值包括所有状态。

## Sandbox.ExperimentalSidecars

ExperimentalSidecars 提供对 Sandbox Sidecar 容器的操作。

实验性：API 可能会发生变化。

### 创建

```go
Create(ctx context.Context, name string, image *Image, params *SidecarCreateParams) (*SidecarContainer, error)
```

创建在沙盒中启动一个新的 sidecar 容器。图像必须
在传递给 Create 之前已经通过调用 `Image.Build` 来构建。

**参数** (`SidecarCreateParams`)
SidecarCreateParams 保存用于创建 sidecar 容器的选项。

* `Command` (`[]string`)：启动时在 sidecar 容器中运行的命令。
* `Env` (`map[string]string`): Env 是在 sidecar 容器中设置的环境变量。
* `Secrets` (`[]*Secret`)：作为环境变量注入 sidecar 容器的秘密。
* `Workdir` (`string`): Workdir 设置 sidecar 容器的工作目录。
* `Volumes` (`map[string]*Volume`)：要挂载到 sidecar 容器中的卷，由挂载路径指定。
* `CloudBucketMounts` (`map[string]*CloudBucketMount`)：CloudBucketMounts 挂载到 sidecar 容器中，由挂载路径键入。不支持 GPU 沙箱。
* `OutboundCIDRAllowlist` (`*Allowlist`)：OutboundCIDRAllowlist 将 sidecar 的出站流量限制到这些 CIDR。独立于主容器； nil 表示允许所有 CIDR。具有空条目的非零允许列表会阻止所有外部出口，同时保留与主容器的连接。
* `OutboundDomainAllowlist` (`*Allowlist`)：OutboundDomainAllowlist 将 sidecar 的出站 TLS 连接（端口 443）限制到这些 SNI 域。支持通配符前缀 (\*.example.com)。独立于主容器。
* `IncludeOidcIdentityToken` (`bool`): IncludeOidcIdentityToken 为 sidecar 提供一个 MODAL\_IDENTITY\_TOKEN 环境变量，用于基于 OIDC 的身份验证（例如，到 AWS、GCP）。该令牌标识 sidecar 容器本身，而不是主容器。不支持 GPU 沙盒； Create 为它们返回一个 InvalidError 。
* `Proxy` (`*Proxy`)：代理通过模态代理路由 sidecar 的出站流量，为其提供独立于主容器的自己的静态出站 IP。不支持 GPU 沙盒； Create 为它们返回一个 InvalidError 。* `PTY` (`bool`): PTY 设置是否为 sidecar 容器启用 PTY。
* `ExperimentalMemoryReserveConsumeMiB` (`int`): ExperimentalMemoryReserveConsumeMiB 是内存，以 MiB 为单位，sidecar 从 Sandbox 的 sidecar 内存预留中消耗（vm\_sidecar\_memory\_reserve\_mib 实验选项）；零消耗掉剩下的一切。被沙箱忽略而没有保留。实验性的。

### 获取

```go
Get(ctx context.Context, name string, params *SidecarGetParams) (*SidecarContainer, error)
```

Get 按名称返回 sidecar 容器。

**参数** (`SidecarGetParams`)

SidecarGetParams 包含用于按名称检索 sidecar 的选项。

* `IncludeTerminated` (`bool`)

### 列表

```go
List(ctx context.Context, params *SidecarListParams) ([]*SidecarContainer, error)
```

List 返回所有 sidecar 容器（不包括主容器）。

**参数** (`SidecarListParams`)
SidecarListParams 包含列出 sidecar 的选项。

* `IncludeTerminated` (`bool`)

## 沙箱.文件系统

文件系统为此沙箱提供高级文件系统操作。

### 从本地复制

```go
CopyFromLocal(ctx context.Context, localPath, remotePath string, params *SandboxFilesystemCopyFromLocalParams) error
```

CopyFromLocal 将本地文件复制到沙箱中。

RemotePath 必须是沙盒中文件的绝对路径。
如果需要，将创建父目录。远程文件被覆盖
如果它已经存在。

如果父组件为 则返回 `SandboxFilesystemNotADirectoryError`
RemotePath 不是目录， `SandboxFilesystemIsADirectoryError` 如果
RemotePath 指向一个目录，`SandboxFilesystemPermissionError` if
写入权限被拒绝，或者如果 localPath 不存在，则出现 \*os.PathError
存在、是目录或无法读取。

**参数** (`SandboxFilesystemCopyFromLocalParams`)

SandboxFilesystemCopyFromLocalParams 保存 `SandboxFilesystem.CopyFromLocal` 的可选参数。

*没有可配置选项。*

### 复制到本地

```go
CopyToLocal(ctx context.Context, remotePath, localPath string, params *SandboxFilesystemCopyToLocalParams) (retErr error)
```

CopyToLocal 将文件从沙盒复制到本地路径。

RemotePath 必须是沙盒中文件的绝对路径。
如果需要，将创建 localPath 的父目录。本地文件是
如果已经存在则覆盖。

如果远程路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemIsADirectoryError` 如果远程路径指向一个目录，
`SandboxFilesystemFileTooLargeError` 如果文件超出读取大小限制，
或 `SandboxFilesystemPermissionError` 如果读取权限被拒绝。

**参数** (`SandboxFilesystemCopyToLocalParams`)

SandboxFilesystemCopyToLocalParams 保存 `SandboxFilesystem.CopyToLocal` 的可选参数。

*没有可配置选项。*

### 列表文件

```go
ListFiles(ctx context.Context, remotePath string, params *SandboxFilesystemListFilesParams) ([]FileInfo, error)
```

ListFiles 列出 Sandbox 目录中的文件和目录。

RemotePath 必须是沙盒中目录的绝对路径。
返回按名称排序的 `FileInfo` 对象切片。

如果路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemNotADirectoryError` 如果路径不是目录，
或 `SandboxFilesystemPermissionError` 如果读取权限被拒绝。

**参数** (`SandboxFilesystemListFilesParams`)

SandboxFilesystemListFilesParams 保存 `SandboxFilesystem.ListFiles` 的可选参数。*没有可配置选项。*

### 建立目录

```go
MakeDirectory(ctx context.Context, remotePath string, params *SandboxFilesystemMakeDirectoryParams) error
```

MakeDirectory 在沙箱中创建一个新目录。

RemotePath 必须是沙盒中的绝对路径。

当 params.CreateParents 为 true 时（params 为 nil 时默认），任何
创建了缺少的父目录并且调用是幂等的（成功
如果该目录已经存在）。如果为 false，则直接父级必须
已存在且路径不得已存在。

如果父级不存在则返回 `SandboxFilesystemNotFoundError` 并且
CreateParents 为 false，`SandboxFilesystemPathAlreadyExistsError` 如果
路径已存在，`SandboxFilesystemNotADirectoryError` 如果路径
组件不是目录，`SandboxFilesystemPermissionError`如果
不允许创建，或者 `InvalidError` 如果安装不允许
支持这个操作。

**参数** (`SandboxFilesystemMakeDirectoryParams`)

SandboxFilesystemMakeDirectoryParams 保存 `SandboxFilesystem.MakeDirectory` 的可选参数。

* `CreateParents` (`*bool`): CreateParents 控制是否自动创建缺失的父目录。当 nil 时默认为 true。

### 读取字节

```go
ReadBytes(ctx context.Context, remotePath string, params *SandboxFilesystemReadParams) ([]byte, error)
```

ReadBytes 从沙盒中读取文件并以字节形式返回其内容。

RemotePath 必须是沙盒中文件的绝对路径。

如果路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemIsADirectoryError` 如果路径指向一个目录，`SandboxFilesystemFileTooLargeError` 如果文件超出读取大小限制，
或 `SandboxFilesystemPermissionError` 如果读取权限被拒绝。

**参数** (`SandboxFilesystemReadParams`)

SandboxFilesystemReadParams 保存 `SandboxFilesystem.ReadBytes` 和 `SandboxFilesystem.ReadText` 的可选参数。

*没有可配置选项。*

### 阅读文本

```go
ReadText(ctx context.Context, remotePath string, params *SandboxFilesystemReadParams) (string, error)
```

ReadText 从 Sandbox 中读取文件并以 UTF-8 字符串形式返回其内容。

RemotePath 必须是沙盒中文件的绝对路径。

如果路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemIsADirectoryError` 如果路径指向一个目录，
`SandboxFilesystemFileTooLargeError` 如果文件超出读取大小限制，
或 `SandboxFilesystemPermissionError` 如果读取权限被拒绝。

**参数** (`SandboxFilesystemReadParams`)
SandboxFilesystemReadParams 保存 `SandboxFilesystem.ReadBytes` 和 `SandboxFilesystem.ReadText` 的可选参数。

*没有可配置选项。*

### 删除

```go
Remove(ctx context.Context, remotePath string, params *SandboxFilesystemRemoveParams) error
```

删除沙箱中的文件或目录。

RemotePath 必须是沙盒中的绝对路径。当remotePath是一个
目录和 params.Recursive 为 false（当 params 为 nil 时默认），
仅当它为空时才会被删除。当 Recursive 为 true 时，目录和所有
其内容被删除。并非所有安装都支持递归删除。

如果路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemDirectoryNotEmptyError` 如果 Recursive 为 false 并且
目录不为空，如果删除则为 `SandboxFilesystemPermissionError`不允许，或者 `InvalidError` 如果安装不支持此操作。

**参数** (`SandboxFilesystemRemoveParams`)

SandboxFilesystemRemoveParams 保存 `SandboxFilesystem.Remove` 的可选参数。

* `Recursive` (`bool`): Recurisve 控制是否递归删除已删除目录的内容。当 nil 时默认为 false。

### 统计

```go
Stat(ctx context.Context, remotePath string, params *SandboxFilesystemStatParams) (*FileInfo, error)
```

Stat 返回沙箱中单个文件、目录或符号链接的元数据。

RemotePath 必须是沙盒中的绝对路径。如果remotePath是
符号链接，返回的 `FileInfo` 描述了符号链接本身，而不是
它指向的目标。

如果路径不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemNotADirectoryError` 如果路径的非叶组件
不是目录，或者 `SandboxFilesystemPermissionError` 如果是路径
组件不可搜索。

**参数** (`SandboxFilesystemStatParams`)

SandboxFilesystemStatParams 保存 `SandboxFilesystem.Stat` 的可选参数。

*没有可配置选项。*

### 观看

```go
Watch(
	ctx context.Context,
	remotePath string,
	params *SandboxFilesystemWatchParams,
) (iter.Seq2[FileWatchEvent, error], error)
```

观察沙盒中的路径以了解文件系统更改。

RemotePath 必须是沙盒中的绝对路径。如果它指向一个
文件，报告该文件的事件。如果它指向一个目录，
报告直接位于其中的条目的事件。设置params.Recursive
还接收所有嵌套子目录的事件。如果remotePath是
符号链接，它遵循已解析下的事件引用路径
目标。

当发生变化时，返回的 `iter.Seq2` 会产生 `FileWatchEvent` 值，
直到超时时间过去，调用者从范围循环中中断，ctx 为
取消，或者沙盒被终止。远程观看过程不是
直到迭代开始为止，因此序列永远不会超过
什么也不启动。

设置 params.Filter 以限制发出哪些事件类型。零过滤器
允许所有类型；空切片会抑制所有事件。

零 params.Timeout 无限期地监视，而零 params.Timeout
立即返回，无需等待事件。否则持续时间为
四舍五入到整秒，当它过去时迭代器停止
而不返回错误。

传递 nil 参数作为默认值（无过滤器、非递归、无超时）。

如果remotePath不存在则返回`SandboxFilesystemNotFoundError`，
`SandboxFilesystemPermissionError` 如果手表访问被拒绝，或者
`InvalidError` 如果文件系统不支持观看。

**参数** (`SandboxFilesystemWatchParams`)

SandboxFilesystemWatchParams 保存 `SandboxFilesystem.Watch` 的可选参数。

* `Filter` (`[]FileWatchEventType`)
* `Recursive` (`bool`)* `Timeout` (`*time.Duration`)：超时是观看的最大时长。零超时无限期地监视，而零超时立即返回而不等待事件。持续时间向下舍入到最接近的整数秒数。

### 写入字节

```go
WriteBytes(ctx context.Context, data []byte, remotePath string, params *SandboxFilesystemWriteParams) error
```

WriteBytes 将二进制内容写入沙箱中的文件。

RemotePath 必须是沙盒中文件的绝对路径。
如果需要，将创建父目录。远程文件被覆盖
如果它已经存在。

如果父组件为 `SandboxFilesystemNotADirectoryError`，则返回
RemotePath 不是目录， `SandboxFilesystemIsADirectoryError` 如果
RemotePath 指向一个目录，或者`SandboxFilesystemPermissionError`
如果写权限被拒绝。

**参数** (`SandboxFilesystemWriteParams`)
SandboxFilesystemWriteParams 保存 `SandboxFilesystem.WriteBytes` 和 `SandboxFilesystem.WriteText` 的可选参数。

*没有可配置选项。*

### 写入文本

```go
WriteText(ctx context.Context, data string, remotePath string, params *SandboxFilesystemWriteParams) error
```

WriteText 将 UTF-8 文本写入沙箱中的文件。

RemotePath 必须是沙盒中文件的绝对路径。
如果需要，将创建父目录。远程文件被覆盖
如果它已经存在。

如果父组件为 `SandboxFilesystemNotADirectoryError`，则返回
RemotePath 不是目录， `SandboxFilesystemIsADirectoryError` 如果
RemotePath 指向一个目录，或者`SandboxFilesystemPermissionError`
如果写权限被拒绝。

**参数** (`SandboxFilesystemWriteParams`)

SandboxFilesystemWriteParams 保存 `SandboxFilesystem.WriteBytes` 和 `SandboxFilesystem.WriteText` 的可选参数。

*没有可配置选项。*

## 沙箱.日志

日志提供对此沙箱发出的入口点日志的访问。

### 获取

```go
Fetch(
	ctx context.Context,
	since time.Time,
	params *SandboxLogFetchParams,
) (iter.Seq2[LogEntry, error], error)
```

Fetch 获取与日期范围和过滤器相对应的沙箱入口点日志。

因为是时间范围的开始。 params.Until 默认为当前
时间。该序列按时间顺序生成 `LogEntry` 值。

**参数** (`SandboxLogFetchParams`)

SandboxLogFetchParams 是用于获取沙箱日志的选项。

* `Until` (`*time.Time`)：直到时间范围结束。它默认为当前时间。
* `Source` (`LogSource`)：源按 stdout、stderr 或系统过滤日志。零值包括所有来源。
* `SearchText` (`string`)：SearchText 通过搜索文本过滤沙箱日志。

### 尾巴

```go
Tail(ctx context.Context, params *LogTailParams) (iter.Seq2[LogEntry, error], error)
```

Tail 获取最新的沙盒入口点日志。

该序列按时间顺序生成 `LogEntry` 值。

**参数** (`LogTailParams`)

LogTailParams 是用于获取最新日志的选项。

* `Entries` (`int`): Entries 是要返回的日志条目数。默认为 100。
* `Source` (`LogSource`)：源按 stdout、stderr 或系统过滤日志。零值包括所有来源。

## 沙箱.进程

进程提供对以 `Sandbox.Exec` 启动的进程的访问。

### 获取

```go
Get(ctx context.Context, idOrName string, params *ProcessGetParams) (*ContainerProcess, error)
```

Get 恢复此沙箱中以 `Sandbox.Exec` 启动的进程。

进程退出后最多可以恢复 600 秒，只要
沙盒仍在运行。

保存 `ContainerProcess.ProcessID` 中的沙箱 ID 和进程 ID
当你开始这个过程时。在另一个程序中，使用保存的 ID：

```go
sandbox, err := client.Sandboxes.FromID(ctx, savedSandboxID, nil)
if err != nil {
	return err
}
process, err := sandbox.Processes.Get(ctx, savedProcessID, nil)
```

**参数** (`ProcessGetParams`)

ProcessGetParams 保存用于恢复进程的选项。

*没有可配置选项。*