<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱

本页是沙箱的高级指南，沙箱是用于隔离的环境
在 Modal 上执行不受信任的代码，作为 gVisor 容器运行或
硬件虚拟化 microVM。沙箱很有用
用于执行 LLM 生成的代码或隔离用户生成的代码等任务
代码。

有关 `modal.Sandbox` 接口的完整参考文档，请访问我们的 SDK
文档 ([Python](/docs/sdk/py/latest/Sandbox),
[JavaScript](/docs/sdk/js/latest/Sandbox)、[Go](/docs/sdk/go/latest/Sandbox))。

可以使用以下命令创建沙箱
[`Sandbox.create`](/docs/sdk/py/latest/Sandbox#create) 构造函数：

<CodeTabs>{#snippet python()}

```python
sb_app = modal.App.lookup("my-app", create_if_missing=True)
sb = modal.Sandbox.create(app=sb_app)

p = sb.exec("python", "-c", "print('hello')", timeout=3)
print(p.stdout.read())

p = sb.exec("bash", "-c", "for i in {1..10}; do date +%T; sleep 0.5; done", timeout=5)
for line in p.stdout:
    # Avoid double newlines by using end="".
    print(line, end="")

sb.terminate()
```

{/片段}

{#snippet python\_async()}

```python
sb_app = await modal.App.lookup.aio("my-app", create_if_missing=True)
sb = await modal.Sandbox.create.aio(app=sb_app)

p = await sb.exec.aio("python", "-c", "print('hello')", timeout=3)
print(await p.stdout.read.aio())

p = await sb.exec.aio("bash", "-c", "for i in {1..10}; do date +%T; sleep 0.5; done", timeout=5)
async for line in p.stdout:
    # Avoid double newlines by using end="".
    print(line, end="")

await sb.terminate.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("my-app", {
  createIfMissing: true,
});
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image);

const p = await sb.exec(["python", "-c", "print('hello')"], {
  timeoutMs: 3 * 1000,
});
console.log(await p.stdout.readText());

const p2 = await sb.exec(
  ["bash", "-c", "for i in {1..10}; do date +%T; sleep 0.5; done"],
  { timeoutMs: 5 * 1000 },
);
for await (const line of p2.stdout) {
  process.stdout.write(line);
}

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
	"os"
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

	sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)
	defer sb.Terminate(ctx, nil)

	p, _ := sb.Exec(ctx, []string{"python", "-c", "print('hello')"}, &modal.SandboxExecParams{
		Timeout: 3 * time.Second,
	})
	stdout, _ := io.ReadAll(p.Stdout)
	fmt.Println(string(stdout))

	p2, _ := sb.Exec(ctx, []string{"bash", "-c", "for i in {1..10}; do date +%T; sleep 0.5; done"}, &modal.SandboxExecParams{
		Timeout: 5 * time.Second,
	})
	io.Copy(os.Stdout, p2.Stdout)
}
```

{/片段} </CodeTabs>

**注意：**您可以直接使用`python my_script.py`将上面的示例作为脚本运行。这里不需要`modal run`，因为没有[入口点](/docs/guide/apps#entrypoints-for-ephemeral-apps)。

沙盒从外部生成时需要传递 [`App`](/docs/guide/apps)
模态容器的。您可以传入一个常规的 `App` 对象，或者通过名称查找一个
[`App.lookup`](/docs/sdk/py/latest/App#lookup)。 `App.lookup` 上的`create_if_missing` 旗帜
如果不存在，将创建一个具有给定名称的 `App` 。

## 配置

沙箱是通过参数配置的
[`Sandbox.create`](/docs/sdk/py/latest/Sandbox#create)。参考`Sandbox.create`
有关沙盒配置的完整文档，或参阅
[JavaScript](/docs/sdk/js/latest/Sandbox) 和 [Go](/docs/sdk/go/latest/Sandbox)
SDK 参考。

沙箱支持常规 Modal 中几乎所有的配置选项
[函数](/docs/sdk/py/latest/Function)。例如，
[命名图像](/docs/guide/named-images) 和 [卷](/docs/guide/volumes) 只能使用
与函数一样：

<CodeTabs>{#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(
    # prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
    image=modal.Image.from_name("sandbox-pandas"),
    volumes={"/data": modal.Volume.from_name("data-volume", create_if_missing=True)},
    app=sb_app,
)
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(
    # prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
    image=modal.Image.from_name("sandbox-pandas"),
    volumes={"/data": modal.Volume.from_name("data-volume", create_if_missing=True)},
    app=sb_app,
)
```

{/片段}

{#snippet javascript()}

```javascript notest
// prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
const image = await modal.images.fromName("sandbox-pandas");
const volume = modal.volumes.fromName("my-volume");
const sb = await modal.sandboxes.create(app, image, {
  volumes: { "/data": volume },
  workdir: "/repo",
});
```

{/片段}

{#snippet go()}

```go notest
// prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
image, err := mc.Images.FromName(ctx, "sandbox-pandas", nil)
volume := mc.Volumes.FromName("my-volume", nil)
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Volumes: map[string]*modal.Volume{"/data": volume},
  Workdir: "/repo",
})
```

{/片段} </CodeTabs>

显式CPU和内存[资源配置](/docs/guide/sandbox-resources)
对于许多任务来说并不是必需的，因为沙箱可以机会主义地
[超出他们请求的资源](/docs/guide/sandbox-resources#pay-for-what-you-use)
当需要时。可以提供更繁重的工作
确保可用性的额外资源：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("my-app", create_if_missing=True)

sb = modal.Sandbox.create(
    cpu=0.5,
    memory=512,
    app=app,
)
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("my-app", { createIfMissing: true });
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image, {
  cpu: 0.5,
  memoryMiB: 512,
});
```

{/片段}
{#snippet go()}

```go notest
package main

import (
	"context"

	modal "github.com/modal-labs/modal-client/go"
)

func main() {
	ctx := context.Background()
	mc, _ := modal.NewClient()

	app, _ := mc.Apps.FromName(ctx, "my-app", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)

	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		CPU:       0.5,
		MemoryMiB: 512,
	})
}
```

{/片段} </CodeTabs>

沙箱按`max(request, actual)`计费。参见
[沙盒定价](/pricing#sandboxes) 了解费率。

## 返回代码

[Unix风格的退出代码](https://tldp.org/LDP/abs/html/exitcodes.html)报告如何
一个进程退出了。

它们可用于以下两者：

* 以 `Sandbox.exec()` 开头的进程（通过 [`ContainerProcess.returncode`](/docs/sdk/py/latest/container_process#returncode) / [`ContainerProcess.poll()`](/docs/sdk/py/latest/container_process#poll))
* 沙箱本身（通过 [`SandboxStatus.exit_code`](/docs/sdk/py/latest/types#sandboxstatus) / [`Sandbox.status()`](/docs/sdk/py/latest/Sandbox#status)）

有关沙箱终止原因的更多信息，您可以查看其[终止原因](/docs/guide/sandbox-lifecycle#termination-reasons) 和 [`Sandbox.status()`](/docs/sdk/py/latest/Sandbox#status)。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(app=sb_app)

# Read returncode of individual process
p = sb.exec("sh", "-c", "exit 42")
p.wait()
print(p.returncode) # 42

# Read the Sandbox's exit code once it has terminated
sb.terminate(wait=True)
status = sb.status()
print(status.exit_code)
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(app=sb_app)

# Read returncode of individual process
p = await sb.exec.aio("sh", "-c", "exit 42")
await p.wait.aio()
print(p.returncode) # 42

# Read the Sandbox's exit code once it has terminated
await sb.terminate.aio(wait=True)
status = await sb.status.aio()
print(status.exit_code)
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);

// Read returncode of individual process
const p = await sb.exec(["sh", "-c", "exit 42"]);
const returnCode = await p.wait();
console.log(returnCode); // 42

// Read the Sandbox's exit code once it has terminated
await sb.terminate({ wait: true });
const status = await sb.status();
console.log(status.exitCode);
```

{/片段}

{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, nil)

// Read returncode of individual process
p, _ := sb.Exec(ctx, []string{"sh", "-c", "exit 42"}, nil)
returnCode, _ := p.Wait(ctx, nil)
fmt.Println(returnCode) // 42

// Read the Sandbox's exit code once it has terminated
sb.Terminate(ctx, &modal.SandboxTerminateParams{Wait: true})
status, _ := sb.Status(ctx, nil)
if status.ExitCode != nil {
	fmt.Println(*status.ExitCode)
}
```

{/片段} </CodeTabs>

## 环境变量

您可以使用内联机密设置环境变量：

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
secret = modal.Secret.from_dict({"MY_SECRET": "hello"})

sb = modal.Sandbox.create(
    secrets=[secret],
    app=sb_app,
)
p = sb.exec("bash", "-c", "echo $MY_SECRET")
print(p.stdout.read())
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
secret = modal.Secret.from_dict({"MY_SECRET": "hello"})

sb = await modal.Sandbox.create.aio(
    secrets=[secret],
    app=sb_app,
)
p = await sb.exec.aio("bash", "-c", "echo $MY_SECRET")
print(await p.stdout.read.aio())
```

{/片段}

{#snippet javascript()}

```javascript notest
const secret = modal.secrets.fromObject({ MY_SECRET: "hello" });
const image = modal.images.fromRegistry("python:3.13-slim");

const sb = await modal.sandboxes.create(app, image, {
  secrets: [secret],
});
const p = await sb.exec(["bash", "-c", "echo $MY_SECRET"]);
console.log(await p.stdout.readText());
```

{/片段}

{#snippet go()}

```go notest
secret, err := mc.Secrets.FromMap(ctx, map[string]string{"MY_SECRET": "hello"}, nil)
image := mc.Images.FromRegistry("python:3.13-slim", nil)

sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Secrets: []*modal.Secret{secret},
})
p, err := sb.Exec(ctx, []string{"bash", "-c", "echo $MY_SECRET"}, nil)
stdout, err := io.ReadAll(p.Stdout)
fmt.Println(string(stdout))
```

{/片段} </CodeTabs>

## OIDC 身份代币

将`include_oidc_identity_token=True`传递给`modal.Sandbox.create`来注入
`MODAL_IDENTITY_TOKEN` 包含 OIDC 令牌的环境变量
沙盒。请参阅 [OIDC 集成指南](/docs/guide/oidc-integration)
详细信息。

## 自定义图像

就像函数一样，沙箱支持[自定义图像](/docs/guide/images)。这些可以使用[方法链接](/docs/guide/images)或通过引用[外部容器注册表中的现有映像](/docs/guide/existing-images)来定义。

### 将图像构建与沙箱创建分开

为了避免在重建无效图像时阻止创建新沙箱，
建议使用 Modal 的命名图像和沙箱，而不是使用
内联图像定义。

使用 [`Image.build`](/docs/sdk/py/latest/Image#build) 触发
映像构建作为部署流程的一部分或定期构建（例如，在
[计划作业](/docs/guide/cron) 或 CI 管道），然后将结果发布为
[命名图像](/docs/guide/named-images)。将构建包装在 `modal.enable_output()` 中
流式传输其构建日志。

然后沙箱可以使用 [`Image.from_name`](/docs/sdk/py/latest/Image#from_name)
以保证在重建时不会阻塞的方式引用图像。

<CodeTabs>
  {#snippet python()}

```python notest
# build_sandbox_image.py
app = modal.App.lookup("sandbox-app", create_if_missing=True)

# Method-chained image
image = modal.Image.debian_slim().pip_install("pandas")

# Or, for an external registry image with a fixed tag:
# image = modal.Image.from_registry("ubuntu:24.04")

with modal.enable_output():
    image.build(app=app).publish("sandbox-runtime")

# sandbox_app.py
app = modal.App.lookup("sandbox-app", create_if_missing=True)

# prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
image = modal.Image.from_name("sandbox-runtime")
modal.Sandbox.create(app=app, image=image)
```

{/片段}

{#snippet python\_async()}

```python notest
# build_sandbox_image.py
app = await modal.App.lookup.aio("sandbox-app", create_if_missing=True)

# Method-chained image
image = modal.Image.debian_slim().pip_install("pandas")

# Or, for an external registry image with a fixed tag:
# image = modal.Image.from_registry("ubuntu:24.04")

with modal.enable_output():
    await image.build.aio(app)
await image.publish.aio("sandbox-runtime")

# app.py
app = await modal.App.lookup.aio("sandbox-app", create_if_missing=True)

# prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
image = modal.Image.from_name("sandbox-runtime")
await modal.Sandbox.create.aio(app=app, image=image)
```

{/片段}
{#snippet javascript()}

```javascript notest
// build_sandbox_image.ts
const app = await modal.apps.fromName("sandbox-app", {
  createIfMissing: true,
});

const image = modal.images
  .fromRegistry("python:3.13-slim")
  .dockerfileCommands(["RUN pip install pandas"]);

await image.build(app);
await image.publish("sandbox-runtime");

// app.ts
const app = await modal.apps.fromName("sandbox-app", {
  createIfMissing: true,
});

// prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
const image = await modal.images.fromName("sandbox-runtime");
await modal.sandboxes.create(app, image);
```

{/片段}

{#snippet go()}

```go notest
// build_sandbox_image.go
app, err := mc.Apps.FromName(ctx, "sandbox-app", &modal.AppFromNameParams{
	CreateIfMissing: true,
})

image := mc.Images.FromRegistry("python:3.13-slim", nil).
	DockerfileCommands([]string{"RUN pip install pandas"}, nil)

builtImage, err := image.Build(ctx, app, nil)
err = builtImage.Publish(ctx, "sandbox-runtime", nil)

// app.go
app, err = mc.Apps.FromName(ctx, "sandbox-app", &modal.AppFromNameParams{
	CreateIfMissing: true,
})

// prefer named Images in Sandboxes to ensure they are never built during Sandbox launch
image, err = mc.Images.FromName(ctx, "sandbox-runtime", nil)
sb, err := mc.Sandboxes.Create(ctx, app, image, nil)
```

{/片段} </CodeTabs>

<Callout variant="info">

* **Modal 在拉取后将外部图像标签视为不可变。** 对于 [外部注册表](/docs/guide/existing-images) 图像，`Image.build` 始终返回缓存版本 - Modal 不会检测对可变标签（如 `:latest`）的上游更改。
* 要获取新版本的外部注册表映像，请更新部署脚本中的标签（例如，`ubuntu:24.04` → `ubuntu:24.04-20240523`）。

</Callout>

## 使用入口点运行沙箱

在大多数情况下，沙箱被视为可以运行任意命令的通用容器命令。但是，在某些情况下，您可能想要运行单个命令或脚本
作为沙盒的入口点。您可以通过将命令参数传递给
沙箱构造函数：

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create("python", "-m", "http.server", "8080", app=sb_app, timeout=10)
for line in sb.stdout:
    print(line, end="")
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio("python", "-m", "http.server", "8080", app=sb_app, timeout=10)
async for line in sb.stdout:
    print(line, end="")
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "-m", "http.server", "8080"],
  timeoutMs: 10 * 1000,
});
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Command: []string{"python", "-m", "http.server", "8080"},
  Timeout: 10 * time.Second,
})
```

{/片段} </CodeTabs>

此功能对于运行您想要的长期服务最有用
继续在后台运行。请参阅我们的 [Jupyter 笔记本示例](/docs/examples/jupyter_sandbox)
更具体的例子。
## 从其他代码引用沙箱

如果您有正在运行的沙箱，则可以使用 `from_id` 方法引用它。这会返回一个
惰性句柄，在第一个操作之前不执行任何网络 I/O。检查
无论沙盒是否仍在运行，请调用 [`Sandbox.status()`](/docs/guide/sandbox-lifecycle#states)。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(app=sb_app)
sb_id = sb.object_id

# ... later in the program ...

sb2 = modal.Sandbox.from_id(sb_id)
p = sb2.exec("echo", "hello")
print(p.stdout.read())
sb2.terminate()
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(app=sb_app)
sb_id = sb.object_id

# ... later in the program ...

sb2 = modal.Sandbox.from_id(sb_id)
p = await sb2.exec.aio("echo", "hello")
print(await p.stdout.read.aio())
await sb2.terminate.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);
const sbId = sb.sandboxId;

// ... later in the program ...

const sb2 = await modal.sandboxes.fromId(sbId);
const p = await sb2.exec(["echo", "hello"]);
console.log(await p.stdout.readText());
await sb2.terminate();
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, nil)
sbId := sb.SandboxID

// ... later in the program ...

sb2, err := mc.Sandboxes.FromID(ctx, sbId, nil)
defer sb2.Terminate(ctx, nil)
p, err := sb2.Exec(ctx, []string{"echo", "hello"}, nil)
stdout, err := io.ReadAll(p.Stdout)
fmt.Println(string(stdout))
```

{/片段} </CodeTabs>

一个常见的用例是保持沙箱池可用于执行任务
当它们进来时。您可以保留“开放”沙箱的`object_id`列表，并且
重用它们，在使用它们的任何函数中关闭`object_id`。

## 命名沙箱

您可以在创建沙箱时为其指定名称。每个名称在应用程序中必须是唯一的 -
一次只有一个“正在运行”的沙箱可以使用给定名称。请注意，关联的应用程序必须是
已部署的应用程序。一旦沙箱完全停止运行，其名称就可以重复使用。
一些应用程序发现沙箱名称对于确保不超过一个沙箱是有用的。
每个资源或项目运行。如果给定名称的沙箱已经在运行，`create()`
会引发错误。

<CodeTabs>
  {#snippet python()}

```python notest
sb1 = modal.Sandbox.create(app=sb_app, name="my-name")
# This will raise a modal.exception.AlreadyExistsError.
sb2 = modal.Sandbox.create(app=sb_app, name="my-name")
```

{/片段}

{#snippet python\_async()}

```python notest
sb1 = await modal.Sandbox.create.aio(app=sb_app, name="my-name")
# This will raise a modal.exception.AlreadyExistsError.
sb2 = await modal.Sandbox.create.aio(app=sb_app, name="my-name")
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb1 = await modal.sandboxes.create(app, image, { name: "my-name" });
// this will raise an AlreadyExistsError
const sb2 = await modal.sandboxes.create(app, image, { name: "my-name" });
```

{/片段}

{#snippet go()}

```go notest
sb1, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Name: "my-name",
})
// this will return an error
sb2, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Name: "my-name",
})
```

{/片段} </CodeTabs>

可以使用 `from_name()` *但只能从已部署的应用程序中获取指定的沙箱
如果沙盒当前正在运行*。如果没有找到正在运行的沙箱，`from_name()`将引发
一个错误。

<CodeTabs>
  {#snippet python()}

```python notest
sb_app = modal.App.lookup("my-app", create_if_missing=True)
sb1 = modal.Sandbox.create(app=sb_app, name="my-name")
# Returns the currently running Sandbox with the name "my-name" from the
# deployed App named "my-app".
sb2 = modal.Sandbox.from_name("my-app", "my-name")
assert sb1.object_id == sb2.object_id # sb1 and sb2 refer to the same Sandbox
```

{/片段}

{#snippet python\_async()}

```python notest
sb_app = await modal.App.lookup.aio("my-app", create_if_missing=True)
sb1 = await modal.Sandbox.create.aio(app=sb_app, name="my-name")
# Returns the currently running Sandbox with the name "my-name" from the
# deployed App named "my-app".
sb2 = await modal.Sandbox.from_name.aio("my-app", "my-name")
assert sb1.object_id == sb2.object_id # sb1 and sb2 refer to the same Sandbox
```

{/片段}{#snippet javascript()}

```javascript notest
const app = await modal.apps.fromName("my-app", { createIfMissing: true });
const sb1 = await modal.sandboxes.create(app, image, { name: "my-name" });
// returns the currently running Sandbox with the name "my-name" from the
// deployed App named "my-app".
const sb2 = await modal.sandboxes.fromName("my-app", "my-name");
console.assert(sb1.sandboxId === sb2.sandboxId); // sb1 and sb2 refer to the same Sandbox
```

{/片段}

{#snippet go()}

```go notest
app, err := mc.Apps.FromName(ctx, "my-app", &modal.AppFromNameParams{
  CreateIfMissing: true,
})
sb1, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Name: "my-name",
})
// returns the currently running Sandbox with the name "my-name" from the
// deployed App named "my-app".
sb2, err := mc.Sandboxes.FromName(ctx, "my-app", "my-name", nil)
// sb1 and sb2 refer to the same Sandbox
fmt.Println(sb1.SandboxID == sb2.SandboxID)
```

{/片段} </CodeTabs>

沙箱名称只能包含字母数字字符、短划线、句点和下划线，并且必须
少于 64 个字符。

## 标记

沙箱还可以用键值对标记。可以使用这些标签
过滤 `Sandbox.list` 中的结果并
[细分沙盒成本](/docs/guide/sandbox-resources#cost-attribution)。标签是
受这些限制：

* 每个沙盒最多 10 个标签。
* 标签键最多可包含 63 个字符。
* 沙盒上所有标签键和值最多 512 字节。
* 可以在沙盒运行时设置标签，但不能在沙盒终止后设置标签。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sandbox_v1_1 = modal.Sandbox.create("sleep", "10", app=sb_app)
sandbox_v1_2 = modal.Sandbox.create("sleep", "20", app=sb_app)

sandbox_v1_1.set_tags({"major_version": "1", "minor_version": "1"})
sandbox_v1_2.set_tags({"major_version": "1", "minor_version": "2"})

for sandbox in modal.Sandbox.list(app_id=sb_app.app_id):  # All sandboxes.
    print(sandbox.object_id)

for sandbox in modal.Sandbox.list(
    app_id=sb_app.app_id,
    tags={"major_version": "1"},
):  # Also all sandboxes.
    print(sandbox.object_id)

for sandbox in modal.Sandbox.list(
    app_id=sb_app.app_id,
    tags={"major_version": "1", "minor_version": "2"},
):  # Just the latest sandbox.
    print(sandbox.object_id)
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sandbox_v1_1 = await modal.Sandbox.create.aio("sleep", "10", app=sb_app)
sandbox_v1_2 = await modal.Sandbox.create.aio("sleep", "20", app=sb_app)

await sandbox_v1_1.set_tags.aio({"major_version": "1", "minor_version": "1"})
await sandbox_v1_2.set_tags.aio({"major_version": "1", "minor_version": "2"})

async for sandbox in modal.Sandbox.list.aio(app_id=sb_app.app_id):  # All sandboxes.
    print(sandbox.object_id)

async for sandbox in modal.Sandbox.list.aio(
    app_id=sb_app.app_id,
    tags={"major_version": "1"},
):  # Also all sandboxes.
    print(sandbox.object_id)

async for sandbox in modal.Sandbox.list.aio(
    app_id=sb_app.app_id,
    tags={"major_version": "1", "minor_version": "2"},
):  # Just the latest sandbox.
    print(sandbox.object_id)
```

{/片段}

{#snippet javascript()}

```javascript notest
const sandboxV1_1 = await modal.sandboxes.create(app, image, {
  command: ["sleep", "10"],
});
const sandboxV1_2 = await modal.sandboxes.create(app, image, {
  command: ["sleep", "20"],
});

await sandboxV1_1.setTags({ major_version: "1", minor_version: "1" });
await sandboxV1_2.setTags({ major_version: "1", minor_version: "2" });

// All sandboxes.
for await (const sandbox of modal.sandboxes.list({ appId: app.appId })) {
  console.log(sandbox.sandboxId);
}

// Also all sandboxes.
for await (const sandbox of modal.sandboxes.list({
  appId: app.appId,
  tags: { major_version: "1" },
})) {
  console.log(sandbox.sandboxId);
}

// Just the latest sandbox.
for await (const sandbox of modal.sandboxes.list({
  appId: app.appId,
  tags: { major_version: "1", minor_version: "2" },
})) {
  console.log(sandbox.sandboxId);
}
```

{/片段}

{#snippet go()}

```go notest
sandboxV1_1, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Command: []string{"sleep", "10"},
})
sandboxV1_2, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
  Command: []string{"sleep", "20"},
})

sandboxV1_1.SetTags(ctx, map[string]string{"major_version": "1", "minor_version": "1"})
sandboxV1_2.SetTags(ctx, map[string]string{"major_version": "1", "minor_version": "2"})

// All sandboxes.
it, _ := mc.Sandboxes.List(ctx, &modal.SandboxListParams{
  AppID: app.AppID,
})
for sandbox := range it {
  fmt.Println(sandbox.SandboxID)
}

// Also all sandboxes.
it, _ = mc.Sandboxes.List(ctx, &modal.SandboxListParams{
  AppID: app.AppID,
  Tags:  map[string]string{"major_version": "1"},
})
for sandbox := range it {
  fmt.Println(sandbox.SandboxID)
}

// Just the latest sandbox.
it, _ = mc.Sandboxes.List(ctx, &modal.SandboxListParams{
  AppID: app.AppID,
  Tags:  map[string]string{"major_version": "1", "minor_version": "2"},
})
for sandbox := range it {
  fmt.Println(sandbox.SandboxID)
}
```

{/片段} </CodeTabs>

## 清理客户端资源

当您使用 SDK 中的沙箱句柄与沙箱交互时（例如，
调用`exec()`），它打开与远程沙箱的直接连接并保持
它为后续命令打开。此连接和相关资源是一旦它们闲置一段时间就会自动清理，所以你通常
不需要自己管理它们。

但是，如果您的客户管理大量沙箱，您可以释放
通过调用沙箱上的`detach()`来急切地获取这些资源。这永久
关闭该句柄的所有连接并阻止它打开新的连接。
分离不会终止或以其他方式影响远程沙箱；仅此而已
清理客户端资源。

<CodeTabs>
  {#snippet python()}

```python fixture:sb_app
sb = modal.Sandbox.create(app=sb_app)
sb.detach()
```

{/片段}

{#snippet python\_async()}

```python fixture:sb_app
sb = await modal.Sandbox.create.aio(app=sb_app)
await sb.detach.aio()
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image);
sb.detach();
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, nil)
defer sb.Detach()
```

{/片段} </CodeTabs>