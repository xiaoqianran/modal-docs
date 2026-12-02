# OutboundRouteTLS

OutboundRouteTLS matches connections that carry TLS from the first byte,
by the domain the client requests (SNI), on tcp/443. The connection is
never decrypted. Traffic to these domains on other ports or transports
isn't matched by this route.

```go
type OutboundRouteTLS struct {
	Domains []string // Domains supports "*." prefixes, which match subdomains at any depth but not the domain itself: "*.example.com" matches "a.example.com" and "a.b.example.com", not "example.com". A bare "*" matches all domains.
}
```
