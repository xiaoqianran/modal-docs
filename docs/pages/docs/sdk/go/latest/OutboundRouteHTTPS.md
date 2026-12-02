# OutboundRouteHTTPS

OutboundRouteHTTPS matches HTTPS connections by the domain the client
requests, on tcp/443. The connection is always decrypted, which requires
OutboundPolicy.AllowTLSDecryption, and requests whose Host doesn't match
the requested domain are refused. Traffic to these domains on other ports
or transports isn't matched by this route.

```go
type OutboundRouteHTTPS struct {
	Domains            []string                    // Domains supports "*." prefixes, which match subdomains at any depth but not the domain itself: "*.example.com" matches "a.example.com" and "a.b.example.com", not "example.com". A bare "*" matches all domains.
	HeaderReplacements []OutboundHeaderReplacement // HeaderReplacements are in public beta.
}
```
