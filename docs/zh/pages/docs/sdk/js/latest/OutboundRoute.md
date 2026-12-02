<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站路由

`OutboundPolicy` 的一条规则：它匹配哪个出站流量。

使用静态工厂`OutboundRoute.tls`创建路由，
`OutboundRoute.https`、`OutboundRoute.ip` 和
`OutboundRoute.any`。匹配的流量将返回其原始流量
目的地，除了`any`路由可以阻止它匹配的内容
`block`。路由是不可变的：`block()`返回一个
新路线。

## 任意

```typescript
static any(): OutboundRoute
```

匹配先前没有匹配的路由的所有流量。每一项政策都必须结束
正好有一条 `any` 路线。没有`block`，
它匹配的流量将前往其原始目的地。

## https

```typescript
static https(params: {
  domains: string[];
  headerReplacements?: OutboundHeaderReplacement[];
}): OutboundRoute
```

将 HTTPS 连接与 tcp/443 上的给定域匹配。这些
连接始终被解密，因此必须设置策略
`allowTlsDecryption: true`。 `Host` 标头不匹配的请求
请求的域名被拒绝。其他端口上这些域的流量
或运输与此路线不匹配。

* `params`: .domains 要匹配的域。 `*.` 前缀匹配任何深度的子域，但不匹配域本身：`*.example.com` 匹配 `a.example.com` 和 `a.b.example.com`，而不是 `example.com`。裸露的 `"*"` 匹配所有域。
* `params`：.headerReplacements 在公共测试版中根据匹配的请求设置的标头。参见`OutboundHeaderReplacement`。每个标头都在每个匹配的请求上设置，因此该请求只有一个具有该名称和给定值的标头。请求已有的副本将被删除，无论其情况如何，如果请求没有，则添加标头。路由只能设置每个标头名称一次，忽略大小写。

## ip

```typescript
static ip(params: { cidrs: string[] }): OutboundRoute
```

将任何传输和端口上的所有流量与给定 CIDR 匹配。

* `params`: .cidrs 要匹配的目标 CIDR，例如`"203.0.113.0/24"`。

## tls

```typescript
static tls(params: { domains: string[] }): OutboundRoute
```

匹配从第一个字节到给定字节携带 TLS 的连接
域，按客户端请求的域 (SNI)，在 tcp/443 上。这些
连接永远不会被解密。其他端口上这些域的流量
或运输与此路线不匹配。

* `params`: .domains 要匹配的域。 `*.` 前缀匹配任何深度的子域，但不匹配域本身：`*.example.com` 匹配 `a.example.com` 和 `a.b.example.com`，而不是 `example.com`。裸露的 `"*"` 匹配所有域。

## 块

```typescript
block(): OutboundRoute
```

返回一条新路线，该路线会阻止其匹配的流量。仅
`OutboundRoute.any`支持`block()`。