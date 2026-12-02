<!-- modal-docs: machine-translated zh-CN from English source -->

# 出站标头替换

在与 HTTPS `OutboundRoute` 匹配的请求上设置的标头。

标头值支持使用 `secret` 中的键进行模板化：以 `$` 为前缀的键
秘密中的名称（例如`$API_TOKEN`）被秘密值替换。
文字 `$` 字符写作 `$$`。秘密值永远不会进入
沙盒。

```typescript
interface OutboundHeaderReplacement {
  /**
   * Named {@link Secret} (e.g. from `client.secrets.fromName`) whose keys the
   * header values may reference. Static values need no secret.
   */
  secret?: Secret;
  /** Header name -> header value template. */
  headers: Record<string, string>;
}
```