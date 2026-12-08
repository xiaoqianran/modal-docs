<!-- modal-docs: machine-translated zh-CN from English source -->

# 运行时和平台

运行时和平台定义了在 Modal 上运行的计算的虚拟化、操作系统和 CPU 架构。

## 运行时

运行时是用于在 Modal Worker 主机上运行沙箱的虚拟化和沙箱技术。运行时负责公开操作系统 API、将沙箱与主机和其他租户隔离，并提供高性能。

沙箱在两个运行时之一上运行：

* [**gVisor**](https://gvisor.dev/)，由 Google 开发的容器运行时，它在用户空间内核而不是主机内核中处理系统调用。* **虚拟机** 在其自己的 microVM 中运行每个沙箱，并使用自己的 Linux 内核，通过硬件虚拟化隔离 ([KVM](https://docs.kernel.org/virt/kvm/index.html))。为需要最强隔离的不受信任代码或需要完整 Linux 环境的工作负载选择 VM 运行时，例如在沙箱内运行 Docker、安装 [FUSE](https://man7.org/linux/man-pages/man4/fuse.4.html) 文件系统或使用嵌套 [cgroups](https://man7.org/linux/man-pages/man7/cgroups.7.html) 管理资源。

通过 `runtime` 参数切换运行时，或者保持未设置状态，让 Modal 为您选择。

<CodeTabs>
  {#snippet python()}

```python notest
sb = modal.Sandbox.create(app=sb_app, runtime="vm")  # or: runtime="gvisor"
p = sb.exec("uname", "-srn")
print(p.stdout.read()) # Linux modal 7.2.6
sb.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, { runtime: "vm" });

const p = await sb.exec(["uname", "-srn"]);
console.log(await p.stdout.readText()); // Linux modal 7.2.6
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Runtime: modal.SandboxRuntimeVM,
})
p, err := sb.Exec(ctx, []string{"uname", "-srn"}, nil)
stdout, err := io.ReadAll(p.Stdout)
fmt.Println(string(stdout)) // Linux modal 7.2.6
```

{/片段} </CodeTabs>
### 选择运行时

Modal SDK 将根据您的沙箱规范选择最佳或所需的运行时。例如，[GPU](/docs/guide/gpu) 沙盒目前仅支持 `runtime="gvisor"`。

另一方面，为了在应用程序中运行 Docker，我们建议选择 VM 运行时。

### 在沙箱中运行 Docker

使用VM运行时在沙箱中运行Docker。启动 `dockerd` 作为沙盒入口点并使用 `sb.exec` 运行容器。 Docker 桥上的容器可以相互访问，`/var/lib/docker` 包含在[文件系统快照](/docs/guide/sandbox-snapshots#filesystem-snapshots)中。

<CodeTabs>
  {#snippet python()}

```python notest
# The named Image has Docker installed. It was built and published ahead of time:
#
#     image = (
#         modal.Image.from_registry("ubuntu:24.04")
#         .env({"DEBIAN_FRONTEND": "noninteractive"})
#         .apt_install("docker.io")
#     )
#     image.build(sb_app).publish("sandbox-docker")

sb = modal.Sandbox.create(
    "dockerd",
    app=sb_app,
    # prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
    image=modal.Image.from_name("sandbox-docker"),
    runtime="vm",
    readiness_probe=modal.Probe.with_exec("docker", "info", interval_ms=500),
)
sb.wait_until_ready()

p = sb.exec("docker", "run", "--rm", "alpine", "echo", "hello from Docker")
p.wait()
print(p.stdout.read())

sb.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { Probe } from "modal";

const dockerImage = modal.images
  .fromRegistry("ubuntu:24.04")
  .dockerfileCommands([
    "ENV DEBIAN_FRONTEND=noninteractive",
    "RUN apt-get update && apt-get install -y docker.io",
  ]);

const sb = await modal.sandboxes.create(app, dockerImage, {
  command: ["dockerd"],
  runtime: "vm",
  readinessProbe: Probe.withExec(["docker", "info"], {
    intervalMs: 500,
  }),
});
await sb.waitUntilReady();

const p = await sb.exec(
  ["docker", "run", "--rm", "alpine", "echo", "hello from Docker"],
  { stdout: "pipe" },
);
await p.wait();
console.log(await p.stdout.readText());

await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
dockerImage := mc.Images.FromRegistry("ubuntu:24.04", nil).DockerfileCommands([]string{
	"ENV DEBIAN_FRONTEND=noninteractive",
	"RUN apt-get update && apt-get install -y docker.io",
}, nil)
probe, _ := modal.NewExecProbe(
	[]string{"docker", "info"},
	&modal.ExecProbeParams{Interval: 500 * time.Millisecond},
)
sb, _ := mc.Sandboxes.Create(ctx, app, dockerImage, &modal.SandboxCreateParams{
	Command:        []string{"dockerd"},
	Runtime:        modal.SandboxRuntimeVM,
	ReadinessProbe: probe,
})
sb.WaitUntilReady(ctx, 5*time.Minute, nil)

p, _ := sb.Exec(ctx, []string{
	"docker", "run", "--rm", "alpine", "echo", "hello from Docker",
}, &modal.SandboxExecParams{Stdout: modal.Pipe})
p.Wait(ctx, nil)
stdout, _ := io.ReadAll(p.Stdout)
fmt.Println(string(stdout))

sb.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

### 嵌套虚拟化

嵌套虚拟化允许您在虚拟机 (VM) 内运行虚拟机管理程序，以便 VM 运行时沙盒可以托管其自己的来宾 VM。

通过在 VM 沙盒上设置 `"enable_nested_virt"` 实验选项，特定客户可以使用 [企业计划](/定价) 获得嵌套虚拟化。

```python notest
modal.Sandbox.create(
    app=sb_app,
    runtime="vm",
    experimental_options={"enable_nested_virt": True},
)
```

## 平台

平台定义了操作系统 (OS) 和 CPU 架构对。
某些应用程序需要特定的操作系统，例如 Microsoft Access 需要 Windows。相比之下，跨平台软件需要跨多个操作系统和架构进行构建和测试。

Modal 采用 [Docker](https://docs.docker.com/build/building/multi-platform/) 和 [gVisor](https://gvisor.dev/docs/user_guide/compatibility/linux/amd64/) 使用的标准平台标记方案，支持以下平台：

* `linux/amd64`（默认）
* `linux/arm64`
* `windows/amd64`

<Callout variant="info">

`linux/arm64` 支持处于公测阶段，目前不支持内存快照。如果您遇到任何意外问题，请联系我们。

</Callout>

<Callout variant="info">

macOS 支持计划于 2027 年第一季度提供。如果您想提前访问 `darwin/arm64`，请联系我们。

</Callout>

要选择平台，请在创建 `modal.Image` 期间指定带有受支持平台标签的 `platform=` 参数。

```python notest
img = modal.Image.from_registry("python:3.12-slim", platform="linux/arm64")
```

### 可用性

绝大多数 Modal 主机计算能力为`linux/amd64`，因此该平台上的调度速率限制、突发限额和并发限制最高。

### 平台计费

由于底层硬件成本和操作系统许可费用的差异，平台使用不同的定价。

详情请参阅[定价](/pricing)。