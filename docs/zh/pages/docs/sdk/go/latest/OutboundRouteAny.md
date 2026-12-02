<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由任意

OutboundRouteAny 匹配早期路由不匹配的所有流量。它必须
是 OutboundPolicy 的最后一个路由。

```go
type OutboundRouteAny struct {
	Redirect OutboundRouteAnyRedirect // Redirect is nil to let the traffic through to its original destination; OutboundBlock blocks it.
}
```