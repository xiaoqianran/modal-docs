# OutboundRouteAny

OutboundRouteAny matches all traffic that earlier routes didn't. It must
be the last route of an OutboundPolicy.

```go
type OutboundRouteAny struct {
	Redirect OutboundRouteAnyRedirect // Redirect is nil to let the traffic through to its original destination; OutboundBlock blocks it.
}
```
