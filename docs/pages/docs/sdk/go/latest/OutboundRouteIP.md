# OutboundRouteIP

OutboundRouteIP matches all traffic to a set of destination CIDRs, on any
transport and port.

```go
type OutboundRouteIP struct {
	CIDRs []string
}
```
