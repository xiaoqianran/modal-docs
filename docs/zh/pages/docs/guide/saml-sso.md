<!-- modal-docs: machine-translated zh-CN from English source -->

# 自定义 SAML SSO

<Callout variant="gated-feature">
自定义 SAML SSO 在 <a href="/pricing">企业计划</a> 上可用。请联系 <a href="mailto:sales@modal.com">sales@modal.com</a> 了解更多信息。
</Callout>

您可以使用任何 SAML 2.0 身份提供商 (IdP) 为您的模态工作区配置自定义 SAML SSO。

有关特定于提供商的设置，请参阅我们的 [Okta SSO 文档](/docs/guide/okta-sso)，
[Microsoft Entra SSO 文档](/docs/guide/entra-sso)，或
[Google Workspace SSO 文档](/docs/guide/google-sso)。

## 先决条件

* 采用 [企业](/定价) 计划的工作区* 您想要使用 SSO 配置的工作区中的工作区所有者或工作区管理员角色
* [已验证的电子邮件域](/docs/guide/domain-verification) 适用于您的 IdP 将配置的用户
* 您的身份提供商的管理员权限

## 支持的功能

* 身份提供商 (IdP) 发起的 SSO
* 服务提供商 (SP) 发起的 SSO
* 即时账户配置

## 配置

### 模态 SAML 设置

使用以下设置配置您的 IdP：

|设置|价值|
| ---------- | ------------------------------------------------- |
|实体 ID | `https://www.modal.com` |
| ACS 网址 | `https://modal.com/api/okta/saml/sso/<workspace>` |
|姓名 ID |用户的唯一、稳定的标识符 |
|签名|签署断言，而不仅仅是响应 |
|中继状态 |留空 |

将 `<workspace>` 替换为您的模态工作区名称。如果你以后
[重命名您的工作空间](/docs/guide/workspaces#renaming-a-workspace)，更新
将下面的 ACS URL 和登录 URL 更改为新名称。

ACS URL 包含每个 IdP 的 `okta`。

### 必需的 SAML 属性

您的 IdP 必须发送以下 SAML 属性：

|属性|描述 || ---------| -------------------- |
|电子邮件 |用户的电子邮件地址 |
|名字 |用户的名字 |
|姓氏 |用户的姓氏 |

### 配置步骤

#### 第 1 步：配置您的 IdP

1. 在您的身份提供商中创建新的 SAML 应用程序
2. 将实体ID设置为`https://www.modal.com`
3. 将 ACS URL 设置为 `https://modal.com/api/okta/saml/sso/<workspace>`（将 `<workspace>` 替换为您的工作区名称）
4. 配置所需的 SAML 属性（电子邮件、名字、姓氏）
5. 将NameID设置为用户唯一的、稳定的标识符
6. 确保您的 IdP 签署 SAML 断言，而不仅仅是 SAML 响应
7. 将 RelayState 留空
#### 第 2 步：将您的工作区链接到您的 IdP

如果您还没有，请[验证域名](/docs/guide/domain-verification)
在链接您的工作区之前。

1. 从您的 IdP 获取 SAML 元数据 URL
2.登录https://modal.com并打开工作区设置中的[身份和配置](/settings/workspace-management/identity-and-provisioning)页面
3. 将元数据 URL 粘贴到输入中，然后单击“保存”

如果您的 IdP 未在公共 `https://` URL 发布其元数据，请单击
改为“上传 XML 文件”，并在 IdP 签名时再次上传该文件
证书变更。

#### 步骤 3：测试集成

1. 在 IdP 中分配用户
2. 通过单击 IdP 仪表板中的模态应用程序来测试 IdP 发起的 SSO
3. 通过访问下面的登录 URL 测试 SP 发起的 SSO

已经拥有具有相同电子邮件地址的 Modal 帐户的用户会收到一封电子邮件
连接它。连接会将他们从其他工作区中删除。

#### 步骤 4：在启用“需要 SSO”之前阅读此内容

首先通过您的 IdP 登录 Modal。模式不会让你启用“需要
SSO”，直到完成。

启用“需要 SSO”注销所有成员，并且仅注销登录的成员
然后可以通过您的 IdP 访问工作区。现有的 API 令牌继续有效
直到您撤销它们为止
[会员 API 令牌](/settings/tokens/member-tokens) 页面。

## 登录网址

用户可以从此 URL 开始登录您的工作区。更换
`<workspace>` 与您的工作区名称。

`https://modal.com/login/sso?workspace=<workspace>`