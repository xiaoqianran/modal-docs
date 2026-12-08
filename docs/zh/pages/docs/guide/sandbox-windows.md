<!-- modal-docs: machine-translated zh-CN from English source -->

# Windows 沙箱

<Callout variant="alpha">

功能和定价可能会发生变化。

</Callout>

模态沙箱可以运行 Windows Server 2025。将 Windows 映像传递给
`Sandbox.create()` 和标准沙箱 API（`exec()`、`modal shell`、
[`Sandbox.filesystem`](/docs/guide/sandbox-files#filesystem-api),
[卷](/docs/guide/volumes),
[云桶安装](/docs/guide/cloud-bucket-mounts),
[秘密](/docs/guide/secrets),
[快照](/docs/guide/sandbox-snapshots),
[隧道](/docs/guide/sandbox-networking#forwarding-ports),
[连接令牌](/docs/guide/sandbox-networking#connecting-to-sandboxes-with-http-and-websockets),
和[出站允许列表](/docs/guide/sandbox-networking#outbound-access-control))
开箱即用。

## 开始使用

从Modal的Windows Server 2025开始[命名图像](/docs/guide/named-images)
（`modal/base/windows-server:latest`，或日期固定标签，例如
`modal/base/windows-server:2026-12-03` 用于可重现的构建）：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("windows-sandbox", create_if_missing=True)
image = modal.Image.from_name("modal/base/windows-server:latest")

sb = modal.Sandbox.create(app=app, image=image, cpu=4, memory=8192)
try:
    p = sb.exec("cmd", "/c", "ver && whoami")
    print(p.stdout.read())
finally:
    sb.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("windows-sandbox", {
  createIfMissing: true,
});
const image = await modal.images.fromName("modal/base/windows-server:latest");

const sb = await modal.sandboxes.create(app, image, {
  cpu: 4,
  memoryMiB: 8192,
});
try {
  const p = await sb.exec(["cmd", "/c", "ver && whoami"]);
  console.log(await p.stdout.readText());
} finally {
  await sb.terminate();
}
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
	mc, err := modal.NewClient()
	if err != nil {
		panic(err)
	}

	app, err := mc.Apps.FromName(ctx, "windows-sandbox", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	if err != nil {
		panic(err)
	}
	image, err := mc.Images.FromName(ctx, "modal/base/windows-server:latest", nil)
	if err != nil {
		panic(err)
	}

	sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		CPU:       4,
		MemoryMiB: 8192,
	})
	if err != nil {
		panic(err)
	}
	defer sb.Terminate(ctx, nil)

	p, err := sb.Exec(ctx, []string{"cmd", "/c", "ver && whoami"}, nil)
	if err != nil {
		panic(err)
	}
	stdout, err := io.ReadAll(p.Stdout)
	if err != nil {
		panic(err)
	}
	fmt.Println(string(stdout))
}
```

{/片段} </CodeTabs>

## 自定义图像

通过启动沙盒自定义基础镜像，通过 `exec()` 安装软件包，
并保存一个
[文件系统快照](/docs/guide/sandbox-snapshots#filesystem-snapshots) 作为
[命名图像](/docs/guide/named-images)。

默认情况下，文件系统快照会在 30 天后过期。禁用过期时间
建立一个长期存在的形象（参见
[快照保留](/docs/guide/sandbox-snapshots#snapshot-retention))：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("windows-image-build", create_if_missing=True)
base = modal.Image.from_name("modal/base/windows-server:2026-12-03")

sb = modal.Sandbox.create(app=app, image=base, cpu=4, memory=8192)
try:
    p = sb.exec(
        "powershell",
        "-NoProfile",
        "-Command",
        "$ErrorActionPreference = 'Stop'; "
        "Invoke-WebRequest -UseBasicParsing https://example.com/app.msi -OutFile C:\\app.msi; "
        "$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i C:\\app.msi /qn /norestart'; "
        "if ($p.ExitCode -ne 0) { exit $p.ExitCode }",
    )
    if (code := p.wait()) != 0:
        raise RuntimeError(f"installer failed with exit code {code}")
    sb.snapshot_filesystem(ttl=None).publish("my-windows-env:v1")
finally:
    sb.terminate()

# Launch later from your published Image
sb2 = modal.Sandbox.create(
    app=app,
    image=modal.Image.from_name("my-windows-env:v1"),
    cpu=4,
    memory=8192,
)
try:
    ...
finally:
    sb2.terminate()
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("windows-image-build", {
  createIfMissing: true,
});
const base = await modal.images.fromName(
  "modal/base/windows-server:2026-12-03",
);

const sb = await modal.sandboxes.create(app, base, {
  cpu: 4,
  memoryMiB: 8192,
});
try {
  const p = await sb.exec([
    "powershell",
    "-NoProfile",
    "-Command",
    "$ErrorActionPreference = 'Stop'; " +
      "Invoke-WebRequest -UseBasicParsing https://example.com/app.msi -OutFile C:\\app.msi; " +
      "$p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i C:\\app.msi /qn /norestart'; " +
      "if ($p.ExitCode -ne 0) { exit $p.ExitCode }",
  ]);
  const code = await p.wait();
  if (code !== 0) {
    throw new Error(`installer failed with exit code ${code}`);
  }
  const custom = await sb.snapshotFilesystem({ ttlMs: null });
  await custom.publish("my-windows-env:v1");
} finally {
  await sb.terminate();
}

// Launch later from your published Image
const customImage = await modal.images.fromName("my-windows-env:v1");
const sb2 = await modal.sandboxes.create(app, customImage, {
  cpu: 4,
  memoryMiB: 8192,
});
try {
  // ...
} finally {
  await sb2.terminate();
}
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
	mc, err := modal.NewClient()
	if err != nil {
		panic(err)
	}

	app, err := mc.Apps.FromName(ctx, "windows-image-build", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	if err != nil {
		panic(err)
	}
	base, err := mc.Images.FromName(ctx, "modal/base/windows-server:2026-12-03", nil)
	if err != nil {
		panic(err)
	}

	sb, err := mc.Sandboxes.Create(ctx, app, base, &modal.SandboxCreateParams{
		CPU:       4,
		MemoryMiB: 8192,
	})
	if err != nil {
		panic(err)
	}
	defer sb.Terminate(ctx, nil)

	p, err := sb.Exec(ctx, []string{
		"powershell",
		"-NoProfile",
		"-Command",
		`$ErrorActionPreference = 'Stop'; Invoke-WebRequest -UseBasicParsing https://example.com/app.msi -OutFile C:\app.msi; $p = Start-Process msiexec.exe -Wait -PassThru -ArgumentList '/i C:\app.msi /qn /norestart'; if ($p.ExitCode -ne 0) { exit $p.ExitCode }`,
	}, nil)
	if err != nil {
		panic(err)
	}
	exitCode, err := p.Wait(ctx, nil)
	if err != nil || exitCode != 0 {
		panic(fmt.Sprintf("installer failed (code=%d, err=%v)", exitCode, err))
	}

	custom, err := sb.SnapshotFilesystem(ctx, &modal.SandboxSnapshotFilesystemParams{
		TTL: modal.NoExpiryTTL,
	})
	if err != nil {
		panic(err)
	}
	if err := custom.Publish(ctx, "my-windows-env:v1", nil); err != nil {
		panic(err)
	}

	// Launch later from your published Image
	customImage, err := mc.Images.FromName(ctx, "my-windows-env:v1", nil)
	if err != nil {
		panic(err)
	}
	sb2, err := mc.Sandboxes.Create(ctx, app, customImage, &modal.SandboxCreateParams{
		CPU:       4,
		MemoryMiB: 8192,
	})
	if err != nil {
		panic(err)
	}
	defer sb2.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

## 桌面和计算机使用

Windows 沙箱包括 `1920x1080` 桌面显示器，因此 GUI 应用程序，
屏幕截图（`Pillow`、`mss`、`pyautogui`）和鼠标/键盘输入（`pyautogui`、`pywinauto`、Windows UI 自动化）直接从 `exec()` 工作。

### 使用内存快照快速部署

为了在评估或计算机使用循环中快速启动，请采取
已启动的[内存快照](/docs/guide/sandbox-snapshots#memory-snapshots)
沙盒并从中恢复。

在拍摄内存快照之前等待所有 `exec()` 调用完成，然后开始
您想要在沙盒快照中打开的任何 GUI 应用程序或后台服务
入口点或 Windows 计划任务（由 `exec()` 启动的进程在以下情况下停止）
`exec()` 退出；看到
[内存快照限制](/docs/guide/sandbox-snapshots#limitations))。

### 实时查看桌面
安装 VNC 服务器（例如 TightVNC + noVNC）并将其公开
`encrypted_ports` 与
[连接令牌](/docs/guide/sandbox-networking#connecting-to-sandboxes-with-http-and-websockets)
用于经过身份验证的浏览器访问，或通过 `unencrypted_ports` 进行原始 VNC
（`5900`）。参见
[观看计算机使用代理通过 VNC 实时工作](/docs/examples/computer_use_vnc)
用于 Modal 上的一般 VNC-over-tunnel 模式。

## 资源和定价

* **CPU：** `0.125` vCPU 最小和默认； CPU 突发的工作方式与
  Linux 沙箱。
* **内存：** `2048` MiB 最小值和默认值。不支持内存爆破然而，所以大小`memory`适合高峰使用。
* **磁盘：** `512` GiB。

Windows 沙盒定价：

|资源 |每秒 |每小时 |
| ---------- | ------------------------ | -------------------- |
| **CPU** | `$0.00005913` / vCPU / s | `$0.2129` / vCPU / 小时 |
| **内存** | `$0.00000667` / GiB / 秒 | `$0.0240` / GiB / 小时 |

有关一般信息，请参阅[沙盒定价和资源](/docs/guide/sandbox-resources)
账单详细信息。

## 限制

* **目录快照：** `snapshot_directory()` 和 `mount_image()` 不是
  支持。
* **Sidecars：** [Sandbox Sidecars](/docs/guide/sandbox-sidecars) 运行 Linux
  仅图像及其
[内存预留](/docs/guide/sandbox-sidecars#resource-configuration) 必须
  为 Windows 沙盒保留至少 `2048` MiB。
* **秘密注入和HTTPS检查：**
  [秘密注入](/docs/guide/outbound-policies#secret-injection) 和
  HTTPS 解密 [出站策略](/docs/guide/outbound-policies) 不是
  支持。 IP/CIDR 和域白名单有效。
* **`block_network=True`:** 使用
  `outbound_policy=modal.OutboundPolicy(routes=[modal.OutboundRoute.any().block()])`
  而是阻止出站流量。
* **SDK 中的驱动器盘符路径：** 传递 `/...` 路径（以 `C:\` 为根，例如
  `/Users/Administrator/app`) 至 `workdir`、`volumes`、`cloud_bucket_mounts`、
  和`Sandbox.filesystem`代替`C:\...`。
* **GPU 和 ARM64：** Windows 沙盒仅在 `x86_64` CPU 上运行。
* **仅限沙箱：** 不支持模态函数、类和端点。