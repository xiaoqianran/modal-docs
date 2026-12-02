<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由TLS

OutboundRouteTLS 匹配从第一个字节开始携带 TLS 的连接，
通过客户端请求的域 (SNI)，在 tcp/443 上。连接是
从未解密。其他端口或传输上到这些域的流量
与此路由不匹配。

```go
type OutboundRouteTLS struct {
	Domains []string // Domains supports "*." prefixes, which match subdomains at any depth but not the domain itself: "*.example.com" matches "a.example.com" and "a.b.example.com", not "example.com". A bare "*" matches all domains.
}
```