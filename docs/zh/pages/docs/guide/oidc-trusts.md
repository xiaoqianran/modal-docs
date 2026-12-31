<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用 OIDC 向 Modal 进行身份验证

<Callout variant="beta" />

<Callout variant="gated-feature">
创建您的第一个 OIDC 信托需要<a href="/pricing">团队或企业计划</a>。
</Callout>

OIDC 信任允许工作负载在 Modal 之外运行，例如 CI 作业、
Kubernetes pod 或云虚拟机在没有存储 Modal 的情况下对 Modal 进行身份验证
令牌。工作负载呈现由其自己的平台发行的身份令牌，并且
Modal 将其交换为可与 Modal SDK 配合使用的短期访问令牌。

本指南涵盖了调用 *into* Modal 的工作负载。验证您的模态框
AWS 等外部服务的功能和沙箱，请参阅
[使用 OIDC 对外部服务进行身份验证](/docs/guide/oidc-integration)。

## 它是如何工作的

许多平台充当[OIDC](https://openid.net/developers/how-connect-works/)
发行者：他们为每个工作负载提供一个签名的 JWT 描述
它是什么，例如 CI 作业的存储库和分支。这个身份令牌
证明工作负载是谁，但本身在 Modal 上没有任何贡献。

OIDC 信任是工作区中的一条规则，规定来自某个组织的身份令牌
给定的发行人，具有给定的受众和一组声明，可以充当给定的
[服务用户](/docs/guide/service-users)。当工作负载呈现身份时
信任的令牌，Modal 根据发行者发布的令牌验证令牌
密钥，根据信任对其进行检查，然后返回访问令牌。

访问令牌携带信任的服务用户的权限。像任何
服务用户，一开始无法访问您的
[环境](/docs/guide/environments)，因此仅授予其角色
工作负载所需的环境。

## 创建信任

要在仪表板中创建信任：

1. 进入您的工作区
   [OIDC 信任设置页面](/settings/workspace-management/oidc)
2. 单击“**创建信任**”3. 填写下面描述的字段
4. 提交表格并复制以`ot-`开头的信托ID。信托 ID
   这不是秘密。

|领域 |描述 |
| ------------------ | ------------------------------------------------------------------------------------------------------------------ |
|名称 |信任的标签，在工作空间内是独一无二的。                                                                |
|发行人网址 |必须与令牌的 `iss` 声明完全匹配。它必须是不带尾部斜杠的 `https` URL。                      |
|观众|必须与令牌的 `aud` 声明匹配。使用特定于 Modal 的值而不是平台的默认受众。    |
|索赔条件 | 1 到 16 之间要求令牌必须完全匹配，例如 `repository` = `acme/deploy`。                   |
|服务用户|工作负载充当的服务用户。选择符合条件的现有一个，或者在您有权限的情况下创建一个。 ||最大会话长度|访问令牌的生命周期。默认值为 1 小时，最长为 12 小时。                               |

具有 **管理 OIDC 信任** 的工作区所有者、经理和成员
(`oidc_trust_manage`) [工作空间权限](/docs/guide/workspace-roles)
可以创建和管理信托。

## 获取身份令牌

使用您在平台上设置的受众向您的平台请求身份令牌
信任。例如，在 GitHub Actions 工作流程中：

```yaml
permissions:
  id-token: write

steps:
  - name: Get identity token
    run: |
      IDENTITY_TOKEN=$(
        curl -sS -H "Authorization: Bearer $ACTIONS_ID_TOKEN_REQUEST_TOKEN" \
          "$ACTIONS_ID_TOKEN_REQUEST_URL&audience=https://modal.com/my-workspace" \
          | jq -r .value
      )
      echo "::add-mask::$IDENTITY_TOKEN"
      echo "IDENTITY_TOKEN=$IDENTITY_TOKEN" >> "$GITHUB_ENV"
```

在 Kubernetes 上，挂载一个
[预计的服务帐户令牌](https://kubernetes.io/docs/tasks/configure-pod-container/configure-service-account/#serviceaccount-token-volume-projection)
与相同的观众。 kubelet 使文件保持最新。

## 使用 Modal 进行身份验证
有两种方法可以将 SDK 与 OIDC 结合使用。

### 使用令牌文件

将 SDK 指向保存身份令牌的文件，它将交换
令牌并为您更新访问令牌：

```bash
export MODAL_OIDC_TOKEN_FILE=/var/run/secrets/modal/token
export MODAL_OIDC_TRUST_ID=ot-12345abcd
```

SDK 在每次更新时都会再次读取该文件，因此该文件必须始终包含
有效的身份令牌。此选项在保留文件的平台上效果最佳
最新的，比如 Kubernetes。

### 使用访问令牌

或者，您可以自行交换身份令牌。这是一个
标准 OIDC 交换：

```bash
curl -sS https://modal.com/api/oauth/token \
  -d grant_type=urn:ietf:params:oauth:grant-type:token-exchange \
  -d subject_token_type=urn:ietf:params:oauth:token-type:jwt \
  -d oidc_trust_id=ot-12345abcd \
  --data-urlencode subject_token="$IDENTITY_TOKEN"
```

响应包含访问令牌及其生命周期（以秒为单位）：

```json
{
  "access_token": "eyJ...",
  "issued_token_type": "urn:ietf:params:oauth:token-type:access_token",
  "token_type": "Bearer",
  "expires_in": 3600
}
```将访问令牌设置为环境变量以将其与 Modal CLI 一起使用
以及 Python、JavaScript 和 Go SDK：

```bash
export MODAL_ACCESS_TOKEN=eyJ...
```

您还可以在创建客户端时直接传递访问令牌：

<CodeTabs>
  {#snippet python()}

```python notest
import modal

client = modal.Client.from_access_token(access_token)
```

{/片段}
{#snippet javascript()}

```javascript notest
import { ModalClient } from "modal";

const modal = new ModalClient({ accessToken });
```

{/片段}
{#snippet go()}

```go notest
mc, err := modal.NewClientWithOptions(&modal.ClientParams{
	AccessToken: accessToken,
})
```

{/片段} </CodeTabs>

SDK 不会续订您提供的访问令牌。设置信任的最大值
会话长度以涵盖您最长的工作，或交换新的身份令牌
在访问令牌过期之前。

## 撤销访问权限

删除信任会立即停止新的交易，并访问之前的代币
已发出约一分钟内停止工作。删除是不可逆的。

要删除仪表板中的信任：

1. 进入【OIDC信任设置页面】(/settings/workspace-management/oidc)
2.在表中找到信任
3. 打开该行的菜单并单击“**删除信任**”

编辑信托的发行人、受众或索赔条件仅影响新的
交流。已颁发的访问令牌在发布之前仍然有效
过期。

## 共享发行人

一些平台使用单个发行者 URL 为所有客户签署令牌。
对这些发行人之一的信托必须包括至少一项索赔条件，即
标识您的帐户、组织或项目。否则，信托将
匹配其他客户的工作负载。

|平台|发行人网址 |可识别您身份的声明 |
| -------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| GitHub 操作 | `https://token.actions.githubusercontent.com` | `repository`、`repository_id`、`repository_owner`、`repository_owner_id` |
| GitLab         | `https://gitlab.com` | `sub`、`project_id`、`project_path`、`namespace_id`、`namespace_path` |
|建筑风筝 | `https://agent.buildkite.com` | `organization_id`、`organization_slug`、`pipeline_id` || HCP 地形 | `https://app.terraform.io` | `sub`、`terraform_organization_id`、`terraform_organization_name`、`terraform_project_id`、`terraform_workspace_id`、`terraform_full_workspace` |
|谷歌 | `https://accounts.google.com` | `sub`、`email`、`hd` |
|莫代尔| `https://oidc.modal.com` | `workspace_id` |