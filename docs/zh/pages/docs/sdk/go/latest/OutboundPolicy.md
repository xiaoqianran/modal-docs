<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站策略

OutboundPolicy 是Sandbox 基于路由的出站网络策略。

路由按顺序评估，第一个匹配的路由决定
流量会发生什么情况：它会前往其原始目的地。最后一个
路由必须是策略的唯一 OutboundRouteAny，它匹配所有流量
没有其他路线匹配，要么允许它通过，要么阻止它。一项政策
以块结尾将过滤 DNS：请求获取 NXDOMAIN 除非
TLS 或 HTTPS 路由与名称匹配。

```go
policy := modal.OutboundPolicy{
	AllowTLSDecryption: true,
	Routes: []modal.OutboundRoute{
		modal.OutboundRouteHTTPS{
			Domains: []string{"api.example.com"},
			HeaderReplacements: []modal.OutboundHeaderReplacement{
				{Secret: secret, Headers: map[string]string{"Authorization": "Bearer $API_TOKEN"}},
			},
		},
		modal.OutboundRouteTLS{Domains: []string{"github.com", "*.github.com"}},
		modal.OutboundRouteIP{CIDRs: []string{"203.0.113.0/24"}},
		modal.OutboundRouteAny{Redirect: modal.OutboundBlock{}},
	},
}
```

```go
type OutboundPolicy struct {
	AllowTLSDecryption bool // AllowTLSDecryption allows Modal to decrypt the Sandbox's TLS traffic on routes that need it, by generating a certificate authority for the Sandbox and attempting to make the Sandbox trust it. It decrypts nothing on its own. OutboundRouteHTTPS requires it. It is fixed when the Sandbox is created. Sandboxes that allow TLS decryption don't support memory snapshots.
	Routes             []OutboundRoute
}
```