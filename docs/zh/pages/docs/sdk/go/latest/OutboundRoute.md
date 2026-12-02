<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由

OutboundRoute 是 OutboundPolicy 中的路由：OutboundRouteTLS，
OutboundRouteHTTPS、OutboundRouteIP 或 OutboundRouteAny。

```go
type OutboundRoute interface{ isOutboundRoute() }
```