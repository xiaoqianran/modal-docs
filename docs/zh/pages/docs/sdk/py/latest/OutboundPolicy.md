<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站策略

```python
class OutboundPolicy(object)
```

控制沙箱出站网络流量流向的路由。

策略是`OutboundRoute`的有序列表。每个出站连接都是
由第一个与其匹配的路由处理，并转到其原始路径
目的地。最后一条路线必须是`OutboundRoute.any()`，它匹配
没有较早的路线匹配的所有内容，要么让它通过，要么，
`.block()`，挡住它。

以 `.block()` 结尾的策略将过滤 DNS：请求获取 NXDOMAIN 除非
`tls` 或 `https` 路由与名称匹配。

**使用**

```python
import modal

secret = modal.Secret.from_name("api-token")

policy = modal.OutboundPolicy(
    allow_tls_decryption=True,
    routes=[
        # Inject a secret-backed header into HTTPS requests.
        modal.OutboundRoute.https(
            domains=["api.example.com"],
            header_replacements=[{"secret": secret, "headers": {"Authorization": "Bearer $API_TOKEN"}}],
        ),
        # Allow TLS connections to these domains.
        modal.OutboundRoute.tls(domains=["github.com", "*.github.com", "pypi.org"]),
        # Allow all traffic to a CIDR range.
        modal.OutboundRoute.ip(cidrs=["203.0.113.0/24"]),
        # Block everything else.
        modal.OutboundRoute.any().block(),
    ],
)

sb = modal.Sandbox.create(app=app, outbound_policy=policy)
```

```python
__init__(self, *, allow_tls_decryption=False, routes)
```

创建出站策略。

**参数**

<Parameter name="allow_tls_decryption" type="bool" defaultValue="False" description="Allow Modal to decrypt the Sandbox&#x27;s TLS traffic on routes that need it, by generating a certificate authority for the Sandbox and attempting to make the Sandbox trust it. Decrypts nothing on its own. Required by HTTPS routes. Fixed when the Sandbox is created. Sandboxes that allow TLS decryption don&#x27;t support memory snapshots." />
<Parameter name="routes" type="Sequence[_OutboundRoute]" description="Ordered routes; the first route that matches a connection handles it. Must end with ⟦T9⟧." />