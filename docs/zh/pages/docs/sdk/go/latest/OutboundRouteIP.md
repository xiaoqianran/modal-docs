<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由IP

OutboundRouteIP 将所有流量匹配到任意一组目标 CIDR
运输和港口。

```go
type OutboundRouteIP struct {
	CIDRs []string
}
```