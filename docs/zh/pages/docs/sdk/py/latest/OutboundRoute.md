<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由

```python
class OutboundRoute(object)
```

`OutboundPolicy` 中的路由：它匹配哪些出站流量。

使用 `OutboundRoute.tls`、`OutboundRoute.https` 创建路线，
`OutboundRoute.ip`和`OutboundRoute.any`工厂。交通路线
匹配到其原始目的地，除了 `any` 路线可以
阻止它匹配的内容。路由是不可变的：`block()`返回新路由。

**使用**

```python
import modal

# Allow TLS connections to a domain and its subdomains.
modal.OutboundRoute.tls(domains=["example.com", "*.example.com"])

# Block everything no earlier route matched.
modal.OutboundRoute.any().block()
```

## tls

```python
tls(cls, *, domains)
```

匹配在 tcp/443 上从第一个字节到 `domains` 之一携带 TLS 的连接。

连接与客户端在 TLS 期间请求的域进行匹配
握手（SNI）。 TLS 路由永远不会解密流量：连接的内容按原样传递。其他域上这些域的流量
端口或传输与此路由不匹配。

**参数**

<Parameter name="domains" type="Sequence[str]" description="Domains to match. A ⟦T16⟧ prefix matches subdomains at any depth but not the domain itself: ⟦T17⟧ matches ⟦T18⟧ and ⟦T19⟧, not ⟦T20⟧. A bare ⟦T21⟧ matches all domains." />

## https

```python
https(cls, *, domains, header_replacements=None)
```

将 HTTPS 连接与 tcp/443 上的 `domains` 之一匹配。

HTTPS 路由总是解密流量，这需要策略
使用 `allow_tls_decryption=True` 创建，即使路线没有
标头替换。 `Host`标头与域不匹配的请求
请求的连接被拒绝。这些域名的流量
此路线不匹配其他港口或运输。

标头值支持使用替换的 `secret` 中的键进行模板化：
密钥中以 `$` 为前缀的密钥名称将替换为密钥值。
文字 `$` 字符写作 `$$`。秘密值永远不会进入
沙箱：它们被注入到容器外部的匹配请求中。

**参数**

<Parameter name="domains" type="Sequence[str]" description="Domains to match. A ⟦T29⟧ prefix matches subdomains at any depth but not the domain itself: ⟦T30⟧ matches ⟦T31⟧ and ⟦T32⟧, not ⟦T33⟧. A bare ⟦T34⟧ matches all domains." />
<Parameter name="header_replacements" type="Sequence[OutboundHeaderReplacement] | None" defaultValue="None" description="Headers to set on matching requests, in public beta. Each entry is a dict with a ⟦T35⟧ key (header name -&gt; value template) and an optional ⟦T36⟧ key: a Secret whose keys the header values may reference. A named Secret (e.g. from ⟦T37⟧) is looked up when the policy is applied. The values of a Secret from ⟦T38⟧ are sent with the policy and aren&#x27;t stored. Persistent Sandboxes and Sandboxes with a GPU or PTY don&#x27;t support them. Each header is set on every matching request, so the request has exactly one header with that name and the given value. Copies the request already has are removed, whatever their case, and the header is added if the request has none. A route can set each header name only once, ignoring case." />

**使用**

```python
secret = modal.Secret.from_name("api-token")

route = modal.OutboundRoute.https(
    domains=["api.example.com"],
    header_replacements=[
        {"secret": secret, "headers": {"Authorization": "Bearer $API_TOKEN"}},
    ],
)
```

## ip

```python
ip(cls, *, cidrs)
```

将任何传输和端口上的所有流量与 `cidrs` 之一相匹配。

**参数**

<Parameter name="cidrs" type="Sequence[str]" description="CIDR ranges to match, e.g. ⟦T40⟧." />

## 任意

```python
any(cls)
```

匹配策略中先前没有匹配的路由的所有流量。

每条`OutboundPolicy`都需要一条`any`路线，作为其最后一条路线
路线。如果没有重定向，它匹配的流量将转到其原始流量
目的地；在路线上拨打`.block()`来阻止它。

## 块

```python
block(self)
```

返回一条新路线，该路线会阻止其匹配的流量。

仅`OutboundRoute.any()`支持`block()`。