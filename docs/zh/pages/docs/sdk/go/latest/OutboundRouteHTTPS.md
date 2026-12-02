<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由HTTPS

OutboundRouteHTTPS 与客户端域的 HTTPS 连接匹配
请求，在 tcp/443 上。连接始终被解密，这需要
OutboundPolicy.AllowTLSDecryption，以及 Host 不匹配的请求
请求的域名被拒绝。其他端口上这些域的流量
或运输与此路线不匹配。

```go
type OutboundRouteHTTPS struct {
	Domains            []string                    // Domains supports "*." prefixes, which match subdomains at any depth but not the domain itself: "*.example.com" matches "a.example.com" and "a.b.example.com", not "example.com". A bare "*" matches all domains.
	HeaderReplacements []OutboundHeaderReplacement // HeaderReplacements are in public beta.
}
```