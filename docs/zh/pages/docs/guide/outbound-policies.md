<!-- modal-docs: machine-translated zh-CN from English source -->

# 出境政策

出站策略允许您控制从[沙箱](/docs/guide/sandboxes) 到沙箱的流量
模态之外的目的地是通过指定一组*路线*来处理的。一个
路由根据目标地址或主机匹配流量并决定什么
发生在该交通上。

当使用模态沙箱运行不受信任的代码时，出站策略允许您
将出站流量限制到一组有限的目的地，以及
将 API 机密注入 HTTP 标头，而无需让机密可见不受信任的工作负载。请参阅[安全](#security) 以获取额外的安全性
使用出站策略的好处。

<Callout variant="info">

出境政策取代了之前的`outbound_cidr_allowlist`，
`outbound_domain_allowlist` 和
`_experimental_outbound_policy` 用于沙箱。
[请参阅迁移指南](/docs/guide/migrate-outbound-policy)。

</Callout>

有关 `modal.OutboundPolicy` 接口的完整参考文档，请访问我们的 SDK
文档 ([Python](/docs/sdk/py/latest/OutboundPolicy),
[JavaScript](/docs/sdk/js/latest/OutboundPolicy),
[转到](/docs/sdk/go/latest/OutboundPolicy))。

<CodeTabs>
  {#snippet python()}

```python notest
import modal

app = modal.App.lookup("sandbox-outbound-policy", create_if_missing=True)

policy = modal.OutboundPolicy(
    routes=[
        # Allow TLS connections to these domains.
        modal.OutboundRoute.tls(domains=["pypi.org", "files.pythonhosted.org"]),
        # Block everything else.
        modal.OutboundRoute.any().block(),
    ],
)

sb = modal.Sandbox.create("sleep", "infinity", app=app, outbound_policy=policy)
```

{/片段}

{#snippet javascript()}

```javascript notest
import { ModalClient, OutboundPolicy, OutboundRoute } from "modal";

const modal = new ModalClient();
const app = await modal.apps.fromName("sandbox-outbound-policy", {
  createIfMissing: true,
});
const image = modal.images.fromRegistry("python:3.13-slim");

const policy = new OutboundPolicy({
  routes: [
    // Allow TLS connections to these domains.
    OutboundRoute.tls({
      domains: ["pypi.org", "files.pythonhosted.org"],
    }),
    // Block everything else.
    OutboundRoute.any().block(),
  ],
});

const sb = await modal.sandboxes.create(app, image, {
  command: ["sleep", "infinity"],
  outboundPolicy: policy,
});
```

{/片段}

{#snippet go()}

```go notest
policy := &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{
		// Allow TLS connections to these domains.
		modal.OutboundRouteTLS{Domains: []string{"pypi.org", "files.pythonhosted.org"}},
		// Block everything else.
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
}

sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command:        []string{"sleep", "infinity"},
	OutboundPolicy: policy,
})
if err != nil {
	return err
}
```

{/片段} </CodeTabs>

## 如何评估路线
路由列表按顺序根据传出流量进行评估。第一个
匹配的路由处理流量，并且后面的路由没有任何影响。

最后一条路由必须是特殊的 *any* 路由，它匹配所有不匹配的流量
已与之前的路线匹配。 `OutboundRoute.any()` 路线意味着
该流量是允许的，`OutboundRoute.any().block()` 表示它是
阻塞，即只允许与之前的路由匹配的流量。

## 路线类型

除了*any*路线外，还有三种路线类型，各有不同
特点。|路线 |比赛|解密流量 |
| ---------------------------------------------------------------- | ---------------------------------------------------------------------------------- | ---------------- |
| `OutboundRoute.ip(cidrs=[...])` |所有传输至所列 IP 范围的任何传输和端口上的流量。        |没有 |
| `OutboundRoute.tls(domains=[...])` | tcp/443 上的 TLS 连接，按客户端请求的域 (SNI)。   |没有 |
| `OutboundRoute.https(domains=[...])` | tcp/443 上的 HTTPS 连接，按客户端请求的域 (SNI)。 |是的 |
| `OutboundRoute.any()` / `OutboundRoute.any().block()` |之前的路线没有匹配的所有内容。                                   |没有 |

IP 路由适合允许流量流向由 IP 寻址的服务，并且
适用于非 TLS 流量，包括 UDP。

TLS 路由
[根据域匹配流量](#matching-and-validating-outbound-domains)，无需拦截或解密
连接。这有[已知限制](#tls-routes)。

使用 HTTPS 路由让 Modal 解密并检查 HTTPS 流量以进行匹配
域。他们需要出站策略设置`allow_tls_decryption=True`
创建沙箱时。 HTTPS 路由启用额外的[安全功能](#security) 和支持
[用 Secret 注入替换标头](#secret-injection)。

## DNS 查找

恶意 DNS 请求可通过在受控域下的名称查找中对数据进行编码来泄露沙箱中的数据。不需要显式连接。

为了防止此类 DNS 渗透，请以 `OutboundRoute.any().block()` 结束策略，阻止（返回 `NXDOMAIN`）进行 DNS 查找，TLS 或 HTTPS 路由中的 [名称匹配域](#matching-and-validating-outbound-domains) 除外。

当策略以 `OutboundRoute.any()` 结尾时，每个名称都会解析。
即使保单结尾为
`OutboundRoute.any().block()`：

* 具有域 `*` 的 TLS 或 HTTPS 路由可以解析每个名称。
* 直接发送到 IP 路由允许的地址（例如公共地址）的查找
  像 `8.8.8.8` 这样的解析器不会被过滤。

## 匹配 IP 范围

`OutboundRoute.ip()` 获取 IPv4 CIDR 列表并允许匹配目标 IPv4
地址。这与传输和端口无关。 IPv6 CIDR 被拒绝，并且 IPv6
流量下降。私有、本地链接和其他保留范围保持被阻止，
不管路线怎么说。

在以 `any().block()` 结尾的策略下，DNS 解析默认处于关闭状态。除非还有 TLS 或 HTTPS 路由按名称提及目的地，否则无法按名称解析目的地。

<CodeTabs>
  {#snippet python()}

```python notest
policy = modal.OutboundPolicy(
    routes=[
        # Allow all traffic to a public IP range, on any port.
        modal.OutboundRoute.ip(cidrs=["52.0.0.0/8"]),
        # Block everything else.
        modal.OutboundRoute.any().block(),
    ],
)
```

{/片段}

{#snippet javascript()}

```javascript notest
const policy = new OutboundPolicy({
  routes: [
    // Allow all traffic to a public IP range, on any port.
    OutboundRoute.ip({ cidrs: ["52.0.0.0/8"] }),
    // Block everything else.
    OutboundRoute.any().block(),
  ],
});
```

{/片段}

{#snippet go()}

```go notest
policy := &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{
		// Allow all traffic to a public IP range, on any port.
		modal.OutboundRouteIP{CIDRs: []string{"52.0.0.0/8"}},
		// Block everything else.
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
}
```

{/片段} </CodeTabs>

## 匹配并验证出站域

TLS 和 HTTPS 路由将指定的域与
TLS 中的 [SNI](https://en.wikipedia.org/wiki/Server_Name_Indication)
握手，Modal 解析主机名本身而不是信任主机名
沙盒选择的目标 IP。没有 SNI 的连接不匹配
这些路线，甚至不是带有`"*"`的路线。 HTTPS 路由进行[额外验证](#https-routes-with-tls-decryption)。

不支持加密的客户端问候 (ECH)。 Modal 只看到外部公众
名称，而不是其中的真实主机名，因此 ECH 连接会匹配
该公共名称将被阻止，除非公共名称与路由匹配。

|域名入口|比赛|不匹配 |
| ---------------- | ---------------------------------- | -------------------------------- || `example.com` | `example.com` | `a.example.com` |
| `*.example.com` | `a.example.com`、`a.b.example.com` | `example.com`、`evilexample.com` |
| `*` |任何域 |                                  |

<CodeTabs>
  {#snippet python()}

```python notest
policy = modal.OutboundPolicy(
    routes=[
        # Allow TLS connections to GitHub, without decrypting them.
        modal.OutboundRoute.tls(domains=["github.com", "*.github.com"]),
        # Allow all traffic to a public IP range, on any port.
        modal.OutboundRoute.ip(cidrs=["52.0.0.0/8"]),
        # Block everything else.
        modal.OutboundRoute.any().block(),
    ],
)
```

{/片段}

{#snippet javascript()}

```javascript notest
const policy = new OutboundPolicy({
  routes: [
    // Allow TLS connections to GitHub, without decrypting them.
    OutboundRoute.tls({ domains: ["github.com", "*.github.com"] }),
    // Allow all traffic to a public IP range, on any port.
    OutboundRoute.ip({ cidrs: ["52.0.0.0/8"] }),
    // Block everything else.
    OutboundRoute.any().block(),
  ],
});
```

{/片段}

{#snippet go()}

```go notest
policy := &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{
		// Allow TLS connections to GitHub, without decrypting them.
		modal.OutboundRouteTLS{Domains: []string{"github.com", "*.github.com"}},
		// Allow all traffic to a public IP range, on any port.
		modal.OutboundRouteIP{CIDRs: []string{"52.0.0.0/8"}},
		// Block everything else.
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
}
```

{/片段} </CodeTabs>

## TLS 路由

TLS 路由不会被解密（[与下面的 HTTPS 路由不同](#https-routes-with-tls-decryption)），因此 `Host` 标头、URL 路径、
和身体从未被检查。

<Callout variant="warning">

两个域可以共享一个 TLS 端点，例如同一 CDN 的两个租户。在某些情况下，
沙箱可以通过发送允许的 SNI 到达没有路由允许的域
加密的 `Host` 标头中的域不匹配，这种技术称为“域前置”。
许多提供商拒绝不匹配的请求，但 TLS 路由本身不会
防止不匹配。

</Callout>

## 使用 TLS 解密的 HTTPS 路由

Modal 还可以通过解密 TLS 连接来验证 `Host` 标头
HTTPS。这些 HTTPS 路由还可以有
指定的标头替换例如[执行秘密注入](#secret-injection)。

要使用 HTTPS 路由，策略必须在创建沙箱时设置 `allow_tls_decryption=True`，并且
以后任何时候都无法更改。设置完成后，Modal 会附加一个本地代理
位于沙盒的出站网络路径上，并生成证书颁发机构
(CA) 沙箱独有。 CA 的证书是
[在创建时安装到沙箱的信任存储中](#tls-trust-inside-the-sandbox)。

如果请求的 SNI 域与 HTTPS 路由匹配，则代理**终止该请求
使用沙箱 CA 生成的证书进行 TLS 连接**。代理拒绝具有不匹配的 SNI/`Host` 标头的请求，并将任何匹配的请求转发到目标
通过单独的 TLS
联系。 Modal 根据 Modal 管理的内容验证这些上游目的地
信任商店。

* 仅解密端口 443 上的 HTTPS。
* 普通 HTTP、其他端口和非 TLS 协议永远不会终止。
* 代理与沙箱对话 HTTP/1.1 或 HTTP/2，无论目的地如何
  从客户提供的协议中选择
  [ALPN](https://en.wikipedia.org/wiki/Application-Layer_Protocol_Negotiation)。
  只要目标支持，gRPC 和其他仅 HTTP/2 的客户端就可以工作
  HTTP/2。不共享协议的客户端和目标会导致 TLS 握手失败。
* 升级请求（例如 WebSocket）通过。

<CodeTabs>
  {#snippet python()}```python notest
policy = modal.OutboundPolicy(
    allow_tls_decryption=True,
    routes=[
        # Decrypt connections to the API, so requests whose Host header doesn't
        # match api.example.com are refused.
        modal.OutboundRoute.https(domains=["api.example.com"]),
        modal.OutboundRoute.any().block(),
    ],
)
```

{/片段}

{#snippet javascript()}

```javascript notest
const policy = new OutboundPolicy({
  allowTlsDecryption: true,
  routes: [
    // Decrypt connections to the API, so requests whose Host header doesn't
    // match api.example.com are refused.
    OutboundRoute.https({ domains: ["api.example.com"] }),
    OutboundRoute.any().block(),
  ],
});
```

{/片段}

{#snippet go()}

```go notest
policy := &modal.OutboundPolicy{
	AllowTLSDecryption: true,
	Routes: []modal.OutboundRoute{
		// Decrypt connections to the API, so requests whose Host header doesn't
		// match api.example.com are refused.
		modal.OutboundRouteHTTPS{Domains: []string{"api.example.com"}},
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
}
```

{/片段} </CodeTabs>

### 沙箱内的 TLS 信任

仅当工作负载信任 HTTPS 路由上的 TLS 终止时才有效
代理中使用的证书颁发机构。在创建时，Modal 将 CA 证书安装在根文件系统的`/etc/modal/sandbox-egress-ca.crt` 中。莫代尔
如果我们将其附加到映像具有的任何现有系统 CA 捆绑包中
能认出来。

Modal还在Sandbox中设置公共环境变量指向
包含 Sandbox CA 证书的 CA 捆绑包：

* `SSL_CERT_FILE`
* `REQUESTS_CA_BUNDLE`
* `CURL_CA_BUNDLE`
* `NODE_EXTRA_CA_CERTS`
* `GRPC_DEFAULT_SSL_ROOTS_FILE_PATH`
Modal安装Sandbox出口CA时，还会设置
`MODAL_SANDBOX_EGRESS_CA_CERT_FILE` 至 `/etc/modal/sandbox-egress-ca.crt` 除非
您已经设置了该变量。该文件仅包含沙盒出口 CA。
Modal SDK 除了其通常的根和任何额外的 CA 之外还信任它
通过环境变量或`.modal.toml`配置的证书。

如果您选择的 HTTP 客户端无法识别这些环境变量，或者
如果您的系统 CA 捆绑包位于我们不附加 CA 的位置
证书，配置客户端读取
`/etc/modal/sandbox-egress-ca.crt` 的证书。

## 秘密注入

<Callout variant="beta" />

将 [Secrets](/docs/guide/secrets) 作为环境变量传递给不受信任的代码
有风险：沙箱中的任何进程都可以读取自己的进程
环境并泄漏密钥。秘密注射可以通过以下方式避免这种情况
声明出站 HTTPS 请求的标头替换
到给定的域。这种替换发生在沙盒之外**，所以**秘密
永远不会出现在沙盒环境中**。

完整的工作演示请参见【秘密注入
示例](/docs/examples/sandbox_secret_injection)。

<CodeTabs>
  {#snippet python()}

```python notest
secret = modal.Secret.from_name("api-token")

outbound_policy = modal.OutboundPolicy(
    allow_tls_decryption=True,
    routes=[
        # Inject a secret-backed Authorization header.
        modal.OutboundRoute.https(
            domains=["example.com"],
            header_replacements=[
                {"secret": secret, "headers": {"Authorization": "Bearer $API_TOKEN"}},
            ],
        ),
        # Inject a static header into requests to another domain.
        modal.OutboundRoute.https(
            domains=["modal.com"],
            header_replacements=[{"headers": {"X-Trace-Token": "trace_abcd"}}],
        ),
        # Allow all other traffic, without decrypting it.
        modal.OutboundRoute.any(),
    ],
)

sb = modal.Sandbox.create(
    "python", "agent.py", app=app, outbound_policy=outbound_policy
)
```

{/片段}

{#snippet javascript()}

```javascript notest
const secret = await modal.secrets.fromName("api-token");

const outboundPolicy = new OutboundPolicy({
  allowTlsDecryption: true,
  routes: [
    // Inject a secret-backed Authorization header.
    OutboundRoute.https({
      domains: ["example.com"],
      headerReplacements: [
        { secret, headers: { Authorization: "Bearer $API_TOKEN" } },
      ],
    }),
    // Inject a static header into requests to another domain.
    OutboundRoute.https({
      domains: ["modal.com"],
      headerReplacements: [{ headers: { "X-Trace-Token": "trace_abcd" } }],
    }),
    // Allow all other traffic, without decrypting it.
    OutboundRoute.any(),
  ],
});

const sb = await modal.sandboxes.create(app, image, {
  command: ["python", "agent.py"],
  outboundPolicy,
});
```

{/片段}

{#snippet go()}

```go notest
secret, err := mc.Secrets.FromName(ctx, "api-token", nil)
if err != nil {
	return err
}

outboundPolicy := &modal.OutboundPolicy{
	AllowTLSDecryption: true,
	Routes: []modal.OutboundRoute{
		// Inject a secret-backed Authorization header.
		modal.OutboundRouteHTTPS{
			Domains: []string{"example.com"},
			HeaderReplacements: []modal.OutboundHeaderReplacement{
				{Secret: secret, Headers: map[string]string{"Authorization": "Bearer $API_TOKEN"}},
			},
		},
		// Inject a static header into requests to another domain.
		modal.OutboundRouteHTTPS{
			Domains: []string{"modal.com"},
			HeaderReplacements: []modal.OutboundHeaderReplacement{
				{Headers: map[string]string{"X-Trace-Token": "trace_abcd"}},
			},
		},
		// Allow all other traffic, without decrypting it.
		modal.OutboundRouteAny{},
	},
}

sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command:        []string{"python", "agent.py"},
	OutboundPolicy: outboundPolicy,
})
if err != nil {
	return err
}
```

{/片段} </CodeTabs>
每个 HTTPS 路由都可以在其匹配的请求上设置标头，如
上面的例子。添加请求没有的标头，以及任何现有的标头
无论情况如何，副本都会被**替换**。一条路由可以设置每个header名称
只有一次。

标头替换支持针对提供的 Secret 的键进行模板化。
在请求时，以 `$` 为前缀的密钥名称将替换为秘密值。
要编写文字 `$`，请将其转义为 `$$`。

没有 `secret` 的替换是静态的，并且使用其标头值逐字注入到请求中时。

## 安全

|保护|它有什么作用 |适用于 |
| ---------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| [固定目的地](#matching-and-validating-outbound-domains) |连接到 Modal 为域解析的地址，而不是沙盒选择的地址。 | `tls` 和 `https` 路线 |
| [域名前端保护](#https-routes-with-tls-decryption) |拒绝 `Host` 标头与请求的域不匹配的请求。               | `https` 航线 || [沙箱之外的秘密](#secret-injection) |将凭据添加到请求中，而工作负载却看不到它们。                    | `https` 带有标头替换的路由 |
| [DNS 渗透保护](#dns-lookups) |阻止数据通过 DNS 查找泄露。                                            |以 `any().block()` 结尾且没有 `*` 域的策略，用于通过沙盒解析器进行查找 |

## 更改正在运行的沙箱的策略

沙盒运行时可以更改出站策略。例如：允许
安装依赖项时进行广泛的访问，然后在代理运行之前对其进行限制。

使用 `set_outbound_policy()` **取代**现有的政策
政策全面。立即生效；建立的联系
不再允许被终止。它可以改变
[哪些 DNS 名称解析](#dns-lookups)，但已缓存的答案是
没有撤销。

* 策略更新适用于所有沙箱，除非它们是使用
  `block_network=True`。
* `allow_tls_decryption` 标志必须与创建时保持相同。

<CodeTabs>
  {#snippet python()}

```python notest
# Start with outbound traffic allowed, for example to install dependencies.
sb = modal.Sandbox.create("sleep", "infinity", app=app)

# ... later, allow only the domains the workload needs.
sb.set_outbound_policy(
    modal.OutboundPolicy(
        routes=[
            modal.OutboundRoute.tls(domains=["api.openai.com"]),
            modal.OutboundRoute.any().block(),
        ],
    )
)

# Or block all outbound traffic.
sb.set_outbound_policy(modal.OutboundPolicy(routes=[modal.OutboundRoute.any().block()]))

# Allow all outbound traffic again.
sb.set_outbound_policy(modal.OutboundPolicy(routes=[modal.OutboundRoute.any()]))
```

{/片段}

{#snippet javascript()}

```javascript notest
// Start with outbound traffic allowed, for example to install dependencies.
const sb = await modal.sandboxes.create(app, image, {
  command: ["sleep", "infinity"],
});

// ... later, allow only the domains the workload needs.
await sb.setOutboundPolicy(
  new OutboundPolicy({
    routes: [
      OutboundRoute.tls({ domains: ["api.openai.com"] }),
      OutboundRoute.any().block(),
    ],
  }),
);

// Or block all outbound traffic.
await sb.setOutboundPolicy(
  new OutboundPolicy({ routes: [OutboundRoute.any().block()] }),
);

// Allow all outbound traffic again.
await sb.setOutboundPolicy(
  new OutboundPolicy({ routes: [OutboundRoute.any()] }),
);
```{/片段}

{#snippet go()}

```go notest
// Start with outbound traffic allowed, for example to install dependencies.
sb, err := mc.Sandboxes.Create(ctx, app, image, &modal.SandboxCreateParams{
	Command: []string{"sleep", "infinity"},
})
if err != nil {
	return err
}

// ... later, allow only the domains the workload needs.
err = sb.SetOutboundPolicy(ctx, &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{
		modal.OutboundRouteTLS{Domains: []string{"api.openai.com"}},
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
})

// Or block all outbound traffic.
err = sb.SetOutboundPolicy(ctx, &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}}},
})

// Allow all outbound traffic again.
err = sb.SetOutboundPolicy(ctx, &modal.OutboundPolicy{
	Routes: []modal.OutboundRoute{modal.OutboundRouteAny{}},
})
```

{/片段} </CodeTabs>

## 与其他沙箱选项结合

* `block_network=True` 不能与出站策略一起使用。政策仅
  `OutboundRoute.any().block()` 还会阻止所有传出流量（尽管入站流量是
  不受影响），并且可以稍后更新。
* `inbound_cidr_allowlist` 不受任何出境政策的影响。
* `outbound_cidr_allowlist`、`outbound_domain_allowlist` 和
  `_experimental_outbound_policy` 被`outbound_policy` 取代。
  [请参阅迁移指南](/docs/guide/migrate-outbound-policy)。
* [模态代理](/docs/guide/proxy-ips) 适用于流量*之后*
  出境政策允许。
* `proxy_traffic_via_sidecar` 也适用于端口 443 上的出站流量，
并且不允许使用 `allow_tls_decryption=True`（HTTPS 需要
  路线）。对于没有 HTTPS 路由的出站策略，流量将被重定向
  *在出站策略允许之后*到代理 sidecar。

## 限制

* 跨 `OutboundPolicy` 的限制：总共 100 条路由，其中 32 条 IP 路由。
  一条出站策略 HTTPS 路由最多可以包含 25 个标头值。一项政策
  可以在其所有标头替换中访问最多 25 个 Secret。
* 带有 `allow_tls_decryption=True` 的沙箱或已设置出站策略的沙箱
  更新后不能再用 a 捕获其内存状态
  [内存快照](/docs/guide/sandbox-snapshots#memory-snapshots)。
* [Sidecars 仍在使用](/docs/guide/sandbox-sidecars#outbound-access-control)
  目前，`outbound_cidr_allowlist` 和 `outbound_domain_allowlist` 选项。
* 对于 HTTPS 路由，无法管理或添加到用于
  上游请求。
* 如果两个路由覆盖了该路由，则只有第一个匹配的 HTTPS 路由应用其标头替换
  相同的域。
* `Secret.from_dict` 不支持标头替换中的秘密
  持久沙箱或带有 GPU 的沙箱。
* 标头替换中的秘密值在创建时和每个 `set_outbound_policy` 上解析
称呼;正在运行的沙箱不会接受稍后对 Secret 的更改。