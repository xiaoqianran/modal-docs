<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站策略

沙箱出站流量的有序规则。

每个连接都由第一个匹配的`OutboundRoute`处理
它，并前往原来的目的地。最后一条路线必须是
`OutboundRoute.any`，与之前的路线不匹配的所有内容相匹配
要么让它通过，要么用 `block()` 阻止它。

以 `.block()` 结尾的策略将过滤 DNS：请求获取 NXDOMAIN 除非
`tls` 或 `https` 路由与名称匹配。

```ts
const secret = await modal.secrets.fromName("api-token");

const policy = new modal.OutboundPolicy({
  allowTlsDecryption: true,
  routes: [
    modal.OutboundRoute.https({
      domains: ["api.example.com"],
      headerReplacements: [
        { secret, headers: { Authorization: "Bearer $API_TOKEN" } },
      ],
    }),
    modal.OutboundRoute.tls({
      domains: ["github.com", "*.github.com", "pypi.org"],
    }),
    modal.OutboundRoute.ip({ cidrs: ["203.0.113.0/24"] }),
    modal.OutboundRoute.any().block(),
  ],
});

const sb = await modal.sandboxes.create(app, image, { outboundPolicy: policy });
```

## 构造函数

```typescript
new OutboundPolicy(params: {
  allowTlsDecryption?: boolean;
  routes: OutboundRoute[];
})
```

* `params`: .allowTlsDecryption 通过为沙箱生成证书颁发机构并尝试让沙箱信任它，允许 Modal 在需要的路由上解密沙箱的 TLS 流量。本身不会解密任何内容。 HTTPS 路由需要。创建沙箱时修复。允许 TLS 解密的沙箱不支持内存快照。默认为`false`。
* `params`: .routes 有序路线；与连接匹配的第一个路由会处理它。必须以一条 `OutboundRoute.any` 路线结束。