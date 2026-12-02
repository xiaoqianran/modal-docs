<!-- modal-docs: machine-translated zh-CN from English source -->

# 网络和安全

沙箱默认是安全的，这意味着默认沙箱具有
无法接受传入的网络连接或访问您的 Modal 资源。

默认情况下，沙箱可以与任何公共 IP 地址建立出站连接。
与专用、链路本地和其他保留范围的连接将被丢弃。

## 阻止所有网络访问

在创建沙箱时设置 `block_network=True` 以防止沙箱进行任何出站
连接。这在沙盒生命周期内是不可撤销的。

<CodeTabs>
  {#snippet python()}

```python notest
sb = modal.Sandbox.create(
    "python", "my_script.py",
    block_network=True,
    app=app,
)
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("sandbox-network", {
  createIfMissing: true,
});
const image = modal.images.fromRegistry("python:3.13-slim");
const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "my_script.py"],
  blockNetwork: true,
});
await sb.terminate();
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
	app, _ := mc.Apps.FromName(ctx, "sandbox-network", &modal.AppFromNameParams{
		CreateIfMissing: true,
	})
	image := mc.Images.FromRegistry("python:3.13-slim", nil)
	sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
		Command:      []string{"python", "my_script.py"},
		BlockNetwork: true,
	})
	sb.Terminate(ctx, nil)
}
```

{/片段} </CodeTabs>

## 出站访问控制

为了进行更精细的出站网络控制，沙盒支持[出站策略](/docs/guide/outbound-policies)。

它们支持基于域名和 CIDR 的每个目的地的阻止和允许访问，以及出站 HTTPS 连接上的每个域的[秘密注入](/docs/guide/outbound-policies#secret-injection)。出站策略可以[在沙盒运行时更改](/docs/guide/outbound-policies#change-the-policy-of-a-running-sandbox)。
例如，仅允许与 PyPI 的 TLS 连接并阻止其他所有连接：

<CodeTabs>
  {#snippet python()}

```python notest
policy = modal.OutboundPolicy(
    routes=[
        modal.OutboundRoute.tls(domains=["pypi.org", "files.pythonhosted.org"]),
        modal.OutboundRoute.any().block(),
    ],
)

sb = modal.Sandbox.create("sleep", "infinity", app=app, outbound_policy=policy)
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  command: ["sleep", "infinity"],
  outboundPolicy: new OutboundPolicy({
    routes: [
      OutboundRoute.tls({ domains: ["pypi.org", "files.pythonhosted.org"] }),
      OutboundRoute.any().block(),
    ],
  }),
});
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command: []string{"sleep", "infinity"},
	OutboundPolicy: &modal.OutboundPolicy{
		Routes: []modal.OutboundRoute{
			modal.OutboundRouteTLS{Domains: []string{"pypi.org", "files.pythonhosted.org"}},
			modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
		},
	},
})
```

{/片段} </CodeTabs>

<Callout variant="info">

`outbound_cidr_allowlist`、`outbound_domain_allowlist` 和
沙盒的`_experimental_outbound_policy` 已被出站策略取代。
[请参阅迁移指南](/docs/guide/migrate-outbound-policy)。

</Callout>

当`block_network`启用时，无法使用出站策略。如果您想阻止出站
沙盒启动时的流量，但后来更改策略，使用仅包含以下内容的 `OutboundPolicy`
`OutboundRoute.any().block()`。默认为阻止 (`any().block()`) 的出站策略具有 [过滤到列出的域的 DNS 查找](/docs/guide/outbound-policies#dns-lookups)。

对于高级 HTTPS 检查，实验性 `proxy_traffic_via_sidecar`
选项将来自主容器的端口 443 上的出站 TCP 流量路由到
[Sidecar](/docs/guide/sandbox-sidecars)。流量被重定向
*在出站策略允许之后*到代理 sidecar。请参阅[通过
Sidecar](/docs/guide/sandbox-sidecars#routing-https-traffic-through-a-sidecar)
了解详情。

## 入站访问控制

使用`inbound_cidr_allowlist`限制哪些IP地址可以连接
通过加密隧道和沙盒连接令牌**入站**到沙盒：

<CodeTabs>
  {#snippet python()}

```python notest
sb = modal.Sandbox.create(
    "python", "-m", "http.server", "8080",
    encrypted_ports=[8080],
    inbound_cidr_allowlist=["203.0.113.0/24"],
    app=app,
)
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "-m", "http.server", "8080"],
  encryptedPorts: [8080],
  inboundCidrAllowlist: ["203.0.113.0/24"],
});
```

{/片段}

{#snippet go()}

```go notest
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command:              []string{"python", "-m", "http.server", "8080"},
	EncryptedPorts:       []int{8080},
	InboundCIDRAllowlist: []string{"203.0.113.0/24"},
})
```

{/片段} </CodeTabs>

`inbound_cidr_allowlist` 未在未加密的隧道上强制执行
(`unencrypted_ports`)，接受来自任何 IP 地址的连接。使用
`encrypted_ports`或`h2_ports`适用于需要限制的端口。

当`block_network`启用时，`inbound_cidr_allowlist`无法使用。

## 使用 HTTP 和 WebSocket 连接到沙箱

您可以通过生成以下内容向沙箱发出经过身份验证的 HTTP 和 WebSocket 请求沙箱连接令牌。他们的工作方式是这样的：

<CodeTabs>
  {#snippet python()}

```python notest
# Start a Sandbox with a server running on port 8080.
sb = modal.Sandbox.create(
    "bash", "-c", "python3 -m http.server 8080",
    app=my_app,
)

# Create a connect token, optionally including arbitrary user metadata.
# Port 8080 is the default and could be omitted here.
creds = sb.create_connect_token(user_metadata={"user_id": "foo"}, port=8080)

# Make an HTTP request, passing the token in the Authorization header.
requests.get(creds.url, headers={"Authorization": f"Bearer {creds.token}"})

# You can also put the token in a `_modal_connect_token` query param.
url = f"{creds.url}/?_modal_connect_token={creds.token}"
ws_url = url.replace("https://", "wss://")
with websockets.connect(ws_url) as socket:
    socket.send("Hello world!")
```

{/片段}

{#snippet javascript()}

```javascript notest
// Start a Sandbox with a server running on port 8080.
const sb = await modal.sandboxes.create(app, image, {
  command: ["bash", "-c", "python3 -m http.server 8080"],
});

// Create a connect token, optionally including arbitrary user metadata.
// Port 8080 is the default and could be omitted here.
const creds = await sb.createConnectToken({
  userMetadata: '{"user_id": "foo"}',
  port: 8080,
});

// Make an HTTP request, passing the token in the Authorization header.
const response = await fetch(creds.url, {
  headers: { Authorization: `Bearer ${creds.token}` },
});
```

{/片段}

{#snippet go()}

```go notest
// Start a Sandbox with a server running on port 8080.
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command: []string{"bash", "-c", "python3 -m http.server 8080"},
})

// Create a connect token, optionally including arbitrary user metadata.
// Port 8080 is the default and could be omitted here.
creds, err := sb.CreateConnectToken(ctx, &modal.SandboxCreateConnectTokenParams{
	UserMetadata: `{"user_id": "foo"}`,
	Port:         8080,
})

// Make an HTTP request, passing the token in the Authorization header.
req, _ := http.NewRequestWithContext(ctx, "GET", creds.URL, nil)
req.Header.Set("Authorization", fmt.Sprintf("Bearer %s", creds.Token))
resp, _ := http.DefaultClient.Do(req)
```

{/片段} </CodeTabs>

在容器中指定端口上运行的服务器将收到经过身份验证的
带有不可欺骗的 `X-Verified-User-Data` 标头的请求，其值为
JSON 序列化元数据作为 `user_metadata` 传递到
`create_connect_token()`。应用程序可以使用它来
例如，确定访问控制。

使用 Sandbox Connect 代币需要记住以下几点：

1. 默认情况下，请求路由到容器中的8080端口。通过`port`
到 `create_connect_token()` 路由到不同的端口。
2. 令牌可以在`Authorization`标头、`_modal_connect_token`中发送
   查询参数，或在 `_modal_connect_token` cookie 中。
3. 如果`_modal_connect_token`设置为查询参数，则结果响应将
   包含一个 `Set-Cookie` 标头，将其设置为 cookie。
4. `user_metadata`必须是JSON可序列化的并且必须小于512
   序列化后的字符。
5. `user_metadata` 被编码到连接令牌本身中，因此它
   不应包含秘密。

### 转发端口

虽然建议使用[Sandbox Connect Tokens](#connecting-to-sandboxes-with-http-and-websockets)对于到容器的 HTTP 请求和 WebSocket 连接，您还可以公开
到互联网的原始 TCP 端口。例如，如果您想运行
沙箱内的服务器需要原始 TCP 连接并处理
身份验证本身。

要转发端口，请在创建端口时将其列为加密或未加密端口
沙盒。然后查找每个端口的隧道以获取其公共 URL：

<CodeTabs>
  {#snippet python()}

```python notest
import requests

sb = modal.Sandbox.create(
    "python",
    "-m",
    "http.server",
    "12345",
    encrypted_ports=[12345],
    readiness_probe=modal.Probe.with_tcp(12345),
    app=my_app,
)

# Blocks until port 12345 is accepting connections
sb.wait_until_ready()

tunnel = sb.tunnels()[12345]

print(f"Connecting to {tunnel.url}...")
print(requests.get(tunnel.url, timeout=5).text)
```

{/片段}

{#snippet javascript()}

```javascript notest
import { Probe } from "modal";

const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "-m", "http.server", "12345"],
  encryptedPorts: [12345],
  readinessProbe: Probe.withTcp(12345),
});

// Blocks until port 12345 is accepting connections
await sb.waitUntilReady();

const tunnel = (await sb.tunnels())[12345];

console.log(`Connecting to ${tunnel.url}...`);
const response = await fetch(tunnel.url);
console.log(await response.text());
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
probe, _ := modal.NewTCPProbe(12345, nil)
sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command:        []string{"python", "-m", "http.server", "12345"},
	EncryptedPorts: []int{12345},
	ReadinessProbe: probe,
})

// Blocks until port 12345 is accepting connections
sb.WaitUntilReady(ctx, 5*time.Minute, nil)

tunnels, _ := sb.Tunnels(ctx, 5*time.Minute, nil)
tunnel := tunnels[12345]

fmt.Printf("Connecting to %s...\n", tunnel.URL())
client := &http.Client{Timeout: 5 * time.Second}
response, _ := client.Get(tunnel.URL())
body, _ := io.ReadAll(response.Body)
response.Body.Close()
fmt.Println(string(body))
sb.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

要在沙箱内运行 `HTTP/2` 服务器，请创建一个使用的加密端口
`HTTP/2`而不是`HTTP/1.1`。其隧道 URL 接受 H2 (HTTP/2 + TLS)
要求：

<CodeTabs>
  {#snippet python()}

```python notest
port = 4359
sb = modal.Sandbox.create(
    app=my_app,
    image=my_image,
    h2_ports=[port],
)
p = sb.exec("python", "my_http2_server.py")

tunnel = sb.tunnels()[port]
print(f"Tunnel URL: {tunnel.url}")
```

{/片段}

{#snippet javascript()}

```javascript notest
const port = 4359;
const sb = await modal.sandboxes.create(app, image, {
  h2Ports: [port],
});
const p = await sb.exec(["python", "my_http2_server.py"]);
const tunnel = (await sb.tunnels())[port];
console.log(`Tunnel URL: ${tunnel.url}`);
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
port := 4359
sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	H2Ports: []int{port},
})
sb.Exec(ctx, []string{"python", "my_http2_server.py"}, nil)
tunnels, _ := sb.Tunnels(ctx, 5*time.Minute, nil)
tunnel := tunnels[port]
fmt.Printf("Tunnel URL: %s\n", tunnel.URL())
sb.Terminate(ctx, nil)
```

{/片段} </CodeTabs>

有关隧道工作原理的更多详细信息，请参阅[隧道指南](/docs/guide/tunnels)。

### 自定义域

<Callout variant="gated-feature">

<a href="/pricing">团队和企业计划</a>提供了沙箱隧道的自定义域。访问<a href="/settings/plans">工作空间设置</a>进行升级。

</Callout>

<Callout variant="beta">

基础设施是生产级的，但加入需要手动设置步骤。

</Callout>默认情况下，沙盒隧道由 `w.modal.host` 的子域提供服务。
在某些情况下，需要通过自定义域提供隧道服务
出于安全原因。这可以通过手动设置实现。

请注意，隧道自定义域与 Modal 中的其他自定义域不同。
其他自定义域使用`CNAME`转发。对于隧道，我们需要使用
`NS` 记录将域委托给 Modal 的名称服务器。

**1.将（子）域委托给 Modal 的名称服务器。**

将 `NS` 记录添加到指向 Modal 名称服务器的 DNS 区域。例如，
要使用 `sandbox.example.com`，请在您的 DNS 提供商的 DNS 提供商的记录中添加以下记录
控制面板：

|名称 |类型 |价值|
| -------------------- | ---- | -------------------- |
| `sandbox.example.com` | NS | `w-ns-a.modal.host.` |
| `sandbox.example.com` | NS | `w-ns-b.modal.host.` |
| `sandbox.example.com` | NS | `w-ns-c.modal.host.` |
| `sandbox.example.com` | NS | `w-ns-d.modal.host.` |

您可以委托您喜欢的任何子域深度（例如`tunnels.a.b.c.example.com`）。

**2.要求 Modal 设置域。**

在 Slack 上联系我们并提供域名。我们将为您启用它
工作区。

**3.创建沙箱时传递自定义域。**

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("my-app", create_if_missing=True)
sb = modal.Sandbox.create(
    "python", "-m", "http.server", "8080",
    encrypted_ports=[8080],
    custom_domain="sandbox.example.com",
    app=app,
)

tunnel = sb.tunnels()[8080]
print(tunnel.url)  # https://[...].sandbox.example.com
```

{/片段}

{#snippet javascript()}

```javascript notest
const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "-m", "http.server", "8080"],
  encryptedPorts: [8080],
  customDomain: "sandbox.example.com",
});

const tunnel = (await sb.tunnels())[8080];
console.log(tunnel.url); // https://[...].sandbox.example.com
await sb.terminate();
```

{/片段}

{#snippet go()}

```go notest
sb, _ := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command:        []string{"python", "-m", "http.server", "8080"},
	EncryptedPorts: []int{8080},
	CustomDomain:   "sandbox.example.com",
})

tunnels, _ := sb.Tunnels(ctx, 5*time.Minute, nil)
tunnel := tunnels[8080]
fmt.Println(tunnel.URL()) // https://[...].sandbox.example.com
sb.Terminate(ctx, nil)
```{/片段} </CodeTabs>

Modal will provision a TLS certificate automatically.生成的沙箱连接令牌
for this sandbox will also use the custom domain.

## 安全模型

Modal Sandboxes are isolated from the host and from other workloads by one of the two
[runtimes](/docs/guide/sandboxes#runtimes) we offer:

* **gVisor**: [gVisor](https://gvisor.dev/) is a container runtime developed by Google
  that implements the Linux system call interface in userspace.系统调用来自
  the Sandbox are handled by gVisor instead of the host kernel, giving stronger
  比普通容器运行时隔离。
* **虚拟机**：沙箱在其自己的虚拟机中运行，并具有自己的 Linux
  内核，通过Linux由CPU的硬件虚拟化隔离
  [KVM](https://docs.kernel.org/virt/kvm/index.html) 虚拟机管理程序。

此页面上的[网络访问控制](#outbound-access-control) 适用于
两个运行时。

此外，沙盒无权访问您的 Modal 中的其他资源
工作区的方式与模态函数的方式[默认](/docs/guide/restricted-access)相同。
因此，任何恶意代码的传播半径都将被限制在沙箱内
本身。