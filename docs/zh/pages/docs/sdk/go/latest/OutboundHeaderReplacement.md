<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站标头替换

OutboundHeaderReplacement 替换 HTTP 请求中的标头
出站路由HTTPS。

每个标头都在每个匹配的请求上设置，因此该请求具有准确的
具有该名称和给定值的一个标头。已复制请求
无论情况如何，都将被删除，并且如果以下情况则添加标头
请求没有。路由只能设置每个标头名称一次，忽略
案例。

标头值支持使用 Secret 中的键进行模板化：带有“$”前缀的键
名称被替换为秘密值。写入文字“$”字符
“$$”。秘密值永远不会进入沙箱。

```go
type OutboundHeaderReplacement struct {
	Secret  *Secret // Secret is a named Secret (e.g. from Client.Secrets.FromName), or nil for static values.
	Headers map[string]string
}
```