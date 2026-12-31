<!-- modal-docs: machine-translated zh-CN from English source -->

# OAuth 客户端

<Callout variant="beta" />

OAuth 2.0 允许服务代表用户在 Modal 中执行操作，例如部署
应用程序，调用函数并创建沙箱。用户选择模态
您的服务无需访问即可访问的工作空间和环境
创建并共享 Modal API 令牌。

例如，假设您正在构建一个工作流调度程序。用户部署了一个
在其`staging`环境中运行并授权您的调度程序访问
它。当工作到期时，您的后端会代表他们调用该函数。的
用户可以在模态仪表板中检查运行情况以及标准使用费用
应用于他们的工作空间，而不授予`production`的访问权限。

要向 Modal 验证您自己的 CI 作业和其他工作负载，请参阅
[使用 OIDC 向 Modal 进行身份验证](/docs/guide/oidc-trusts)。如果您需要
用于向外部服务（例如 AWS）进行身份验证的模态函数或沙箱，
请参阅[使用 OIDC 对外部服务进行身份验证](/docs/guide/oidc-integration)。

## 关键概念

|概念|这意味着什么 |
| ------------ | ------------------------------------------------------------------------------------------------ |
| OAuth 客户端 |用户授权访问 Modal 的服务。                           |
|工作空间 |用户授予服务访问权限的 Modal 资源的集合。 |
|环境 |服务可以在工作空间内起作用的地方，例如`staging`。       |
|范围 |服务可以做什么，例如调用函数。                       |
|格兰特 |一名用户对一项服务在一个工作区中执行操作的权限。             |

## 谁设置集成？

具有 **管理 OAuth 客户端** 的工作区所有者、经理或成员(`oauth_client_manage`) [工作空间权限](/docs/guide/workspace-roles)
可以在该工作区中注册和管理 OAuth 客户端。

任何 [Workspace](/docs/guide/workspaces) 成员都可以将访问权限委托给您的
服务。

## 权限如何工作

您的服务请求**范围**为其所需的操作。用户
选择服务可以访问的[环境](/docs/guide/environments)。
在每个选定的环境中，请求的范围和用户的范围
[角色](/docs/guide/rbac) 必须允许该操作。

|范围 |服务能做什么 |
| ----------------- | -------------------------------------------------------------------------------------------------- |
| `viewer` |读取资源，例如应用程序配置和日志。                            |
| `function_invoke` |查找、读取和调用函数，无需对其他资源进行一般访问。 |
| `contributor` |读取和修改资源，包括部署App和调用Function。    |

一项服务必须至少请求一个作用域，并且可以请求多个作用域
用空格分隔。

例如，如果调度程序只需要调用已部署的函数，
`function_invoke`就足够了。该范围适用于整个函数
选定的环境。

## 如何集成

### 1. 生成签名密钥

客户没有客户秘密。相反，它使用 RSA 签署其请求
只有您持有的私钥，Modal 会根据公钥检查它们
你注册。

使用 OpenSSL 生成 3072 位 RSA 密钥对：

```bash
openssl genrsa -out private-key.pem 3072
openssl rsa -in private-key.pem -pubout -out public-key.pem
```

密钥必须至少为 3072 位。 Modal 拒绝较小的签名
键。

将 `private-key.pem` 保密，例如在您的秘密管理器中。你会
在下一步中向 Modal 注册 `public-key.pem`。

### 2. 注册客户端

<Callout variant="gated-feature">
OAuth 客户端注册可在<a href="/pricing">团队和企业计划</a>上使用。访问<a href="/settings/plans">工作空间设置</a>进行升级。
</Callout>

要在仪表板中注册客户端：

1. 转到您的工作区 [OAuth 客户端设置页面](/settings/oauth-clients)
2. 点击**注册客户端**
3. 填写下面描述的字段
4. 提交表格并复制以`oc-`开头的客户ID。客户
   身份证不是秘密。

|领域 |描述 || ------------- | ------------------------------------------------------------------------------------------------------------------- |
|名称 |当用户批准您的产品时向他们显示。                                                          |
|描述 |告诉用户您的产品通过访问 Modal 来做什么。                                                |
|重定向 URI | Modal 最多可以将用户发送回 20 个 URL。每个人都必须使用`https`，或仅对`localhost`使用`http`。 |
|签名密钥 |您的 RSA 公钥。粘贴 `public-key.pem` 的内容，或提供 JWKS 端点的 URL。        |
使用 JWKS 端点，您可以轮换密钥而无需编辑客户端。每个键
在托管 JWKS 中，必须将其 `kid` 设置为其 SHA-256
[JWK 指纹](https://datatracker.ietf.org/doc/html/rfc7638)。

### 3.授权用户

生成 PKCE 代码验证器和随机 `state` 值，将两者存储在
用户的会话，并将用户重定向到模态：

```
https://modal.com/api/oauth/authorize
  ?response_type=code
  &client_id=oc-12345abcd
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fmodal%2Fcallback
  &code_challenge=<BASE64URL(SHA256(code_verifier))>
  &code_challenge_method=S256
  &scope=contributor
  &state=<state>
```

`redirect_uri` 必须与客户端的重定向 URI 之一完全匹配，
`code_challenge_method` 必须为 `S256`，且`scope` 为必填项。

用户批准后，Modal 将他们重定向到您的重定向 URI，并带有
`code` 和你的 `state`：

```
https://app.example.com/modal/callback?code=<code>&state=<state>
```该重定向 URI 处的回调处理程序应检查 `state` 是否匹配
继续之前存储在用户会话中的值。如果用户拒绝
或者请求无效，重定向带有`error`参数，如
`access_denied`，而不是`code`。

### 4. 获取刷新令牌

从您的后端回调处理程序中，在 60 秒内交换代码。这个
是一个标准的 OAuth 令牌请求，用于对您的客户端进行身份验证
[客户端断言](#client-assertions):

```bash
curl -sS https://modal.com/api/oauth/token \
  -d grant_type=authorization_code \
  -d code="$CODE" \
  -d code_verifier="$CODE_VERIFIER" \
  -d client_id=oc-12345abcd \
  -d client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer \
  -d client_assertion="$CLIENT_ASSERTION" \
  --data-urlencode redirect_uri=https://app.example.com/modal/callback
```

响应包含刷新令牌和用户选择的工作区：

```json
{
  "refresh_token": "ak-...",
  "workspace_id": "ac-12345abcd",
  "workspace_name": "acme",
  "grant_id": "og-12345abcd"
}
```

将刷新令牌加密存储在您的用户记录旁边。它是
您只需保留凭据。

### 5. 使用 Modal 进行身份验证

从刷新令牌、您的客户端 ID 和您的私钥创建一个客户端，
SDK 将为您签署每个请求：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

client = modal.Client.from_oauth_credentials(
    refresh_token,
    oauth_client_id="oc-12345abcd",
    oauth_jwt_key=private_key_pem,
)

app = modal.App.lookup("my-app", environment_name="staging", client=client)
sb = modal.Sandbox.create("echo", "hi", app=app, client=client)
```

{/片段}
{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient({
  oauthRefreshToken: refreshToken,
  oauthClientId: "oc-12345abcd",
  oauthJwtKey: privateKeyPem,
  environment: "staging",
});
```

{/片段}
{#snippet go()}

```go notest
mc, err := modal.NewClientWithOptions(&modal.ClientParams{
	OAuthCredentials: &modal.OAuthCredentialsParams{
		RefreshToken: refreshToken,
		ClientID:     "oc-12345abcd",
		JWTKey:       privateKeyPEM,
	},
	Environment: "staging",
})
```

{/片段} </CodeTabs>

定位用户为您的客户端授权的环境。 Python SDK
需要额外的`modal[oauth]`。

或者，设置与环境变量相同的值：

```bash
export MODAL_OAUTH_REFRESH_TOKEN=ak-...
export MODAL_OAUTH_CLIENT_ID=oc-12345abcd
export MODAL_OAUTH_JWT_KEY="$(cat private-key.pem)"
```

## 客户端断言客户端断言是您使用私钥签名的 JWT。 SDK
为每个请求创建一个，因此您只需要在需要时自己创建一个
直接调用令牌、内省或撤销端点。

|领域 |要求|
| -------------- | -------------------------------------------------------------------------------------------------- |
| `alg`（标题）| `RS256` 或 `PS256`。                                                                     |
| `kid`（标题）|签名密钥的 [JWK 指纹](https://datatracker.ietf.org/doc/html/rfc7638)。 |
| `iss`、`sub` |您的客户 ID。                                                                         |
| `aud` | `https://modal.com/api/oauth/token`，对于每个端点。                                |
| `iat`、`exp` |最多相隔5分钟。                                                                |
| `jti` |每个断言都有一个唯一的值。                                                      |

例如，Python 中的 [joserfc](https://jose.authlib.org/)：

```python notest
import time
import uuid

from joserfc import jwt
from joserfc.jwk import RSAKey

key = RSAKey.import_key(private_key_pem)
now = int(time.time())
client_assertion = jwt.encode(
    {"alg": "RS256", "kid": key.thumbprint()},
    {
        "iss": "oc-12345abcd",
        "sub": "oc-12345abcd",
        "aud": "https://modal.com/api/oauth/token",
        "iat": now,
        "exp": now + 60,
        "jti": str(uuid.uuid4()),
    },
    key,
)
```

## 内省令牌

要检查访问或刷新令牌是否仍处于活动状态，请发送表单编码的`POST` 到 `https://modal.com/api/oauth/introspect` 带有代币和新鲜
[客户端断言](#client-assertions):

```bash
curl -sS https://modal.com/api/oauth/introspect \
  --data-urlencode "token=$ACCESS_TOKEN" \
  -d client_id=oc-12345abcd \
  -d client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer \
  --data-urlencode "client_assertion=$CLIENT_ASSERTION"
```

主动响应包括 `active: true`、`client_id`、`workspace_id` 和
`token_type`（`Bearer` 或 `refresh_token`）。当可用时，`exp` 和 `iat`
过期和发布时间（以 Unix 秒为单位）。不活跃或未知的令牌，
或者发给另一个客户端，返回`{"active": false}`。

## 管理或撤销访问权限

授权将在用户最后一次批准后 365 天到期，并且在以下情况下停止工作：
用户离开工作区。资助结束后，将用户发送至
再次授权流程以获得新的刷新令牌。
用户可以随时管理环境或撤销授权
**外部连接**下的[配置文件设置](/settings/profile)。

当用户断开 Modal 与您的产品的连接时，撤销刷新令牌。
赠款就此结束：

```bash
curl -sS https://modal.com/api/oauth/revoke \
  -d token="$REFRESH_TOKEN" \
  -d token_type_hint=refresh_token \
  -d client_id=oc-12345abcd \
  -d client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer \
  -d client_assertion="$CLIENT_ASSERTION"
```