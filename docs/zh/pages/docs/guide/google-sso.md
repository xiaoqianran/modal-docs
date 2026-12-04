<!-- modal-docs: machine-translated zh-CN from English source -->

# Google Workspace 单点登录

<Callout variant="gated-feature">
Google Workspace SSO 适用于<a href="/pricing">团队和企业套餐</a>。访问<a href="/settings/plans">工作空间设置</a>进行升级。
</Callout>

本指南将 Google Workspace 配置为您的 SAML 身份提供商
模态工作区。它与使用“继续”登录 Modal 是分开的
谷歌”。

## 先决条件

* [团队或企业](/定价) 计划中的工作区
* 您想要的工作空间中的工作空间所有者或工作空间管理员角色
  配置 Google Workspace 单点登录 (SSO)
* [已验证的电子邮件域](/docs/guide/domain-verification) 适用于您的 IdP 将配置的用户
* 您的 Google Workspace 组织的超级管理员权限

## 支持的功能

* 身份提供商 (IdP) 发起的 SSO
* 服务提供商 (SP) 发起的 SSO
* 即时账户配置

## 配置

### 在启用“需要 SSO”之前阅读此内容

首先通过 Google Workspace 登录 Modal。模式不会让你启用
“需要 SSO”，直到满足为止。

启用“需要 SSO”注销所有成员，并且仅注销登录的成员
然后就可以通过 Google Workspace 访问 Workspace。现有 API 令牌保留
一直工作，直到您撤销它们为止
[会员 API 令牌](/settings/tokens/member-tokens) 页面。

### 配置步骤

#### 第 1 步：将模态应用添加到 Google Workspace

1. Sign in to the [Google Admin console](https://admin.google.com/) as a super
   管理员。
2. 导航至“应用程序 > Web 和移动应用程序”。
3. 选择“添加应用程序 > 添加自定义 SAML 应用程序”。
4. Name the application `Modal` and click "Continue".
5. On the "Google Identity Provider details" page, click "Download Metadata"
   to save the IdP metadata XML file, then click "Continue". You'll upload this
   file to Modal in Step 4.有关详细信息，请参阅 Google 的指南
[设置自定义 SAML 应用程序](https://support.google.com/a/answer/6087519)。

#### 步骤 2：配置模态 SAML 设置

在“服务提供商详细信息”页面上，输入以下值。更换
`<workspace>` 与您的模态工作区名称。

|设置|价值|
| ---------------- | ------------------------------------------------- |
| ACS 网址 | `https://modal.com/api/okta/saml/sso/<workspace>` |
|实体 ID | `https://www.modal.com` |
|开始网址 |留空 |
|签署回复 |不勾选 |
|姓名 ID 格式 | `EMAIL` |
|姓名 ID |基本信息 > 主要电子邮件 |

<Callout variant="warning">
如果“起始 URL”有值，则登录失败。不选中“签名响应”，以便 Google 签署 Modal 要求的断言。
</Callout>

实体ID必须完全匹配，包括`https://`和`www`，不能有
尾部斜杠。如果你以后
[重命名您的工作空间](/docs/guide/workspaces#renaming-a-workspace)，更新
新名称的 ACS URL。

单击“继续”。

#### 步骤 3：配置 SAML 属性映射在“属性映射”页面上，为下面的每一行单击“添加映射”。
选择值作为 Google Directory 属性，然后输入名称作为
app 属性完全如图所示。

|名称 |价值|
| ---------| --------------------------------- |
|电子邮件 |基本信息 > 主要电子邮件 |
|名字 |基本信息 > 名字 |
|姓氏 |基本信息 > 姓氏 |

单击“完成”创建应用程序。

#### 第 4 步：将您的 Workspace 链接到 Google Workspace Modal 应用

Google Workspace 不会发布元数据网址，因此您需要上传元数据
而是使用步骤 1 中的文件。如果你还没有，
在链接您的域名之前，请[验证域名](/docs/guide/domain-verification)
工作区。

1.登录https://modal.com并打开工作区设置中的[身份和配置](/settings/workspace-management/identity-and-provisioning)页面。
2. 点击“上传XML文件”并选择您下载的元数据文件
   步骤1。

如果您没有在步骤 1 中下载文件，请在
Google 管理控制台，然后点击其详细信息页面上的“下载元数据”。

#### 步骤 5：分配用户/组并测试集成

1. 在 Google 管理控制台中导航回您的模态应用程序。
2. 打开“用户访问权限”并为所有人或特定用户打开该应用程序
   适当的组织单位或团体。请参阅 Google 的指南
   [打开 SAML 应用程序](https://support.google.com/a/answer/6087519#zippy=%2Cstep-turn-on-your-saml-app)
   了解详细步骤。
3. 要测试集成，请以您指定的用户之一身份登录 Google
   该应用程序已开启。
4. 从 Google Apps 菜单中打开 Modal 应用程序以启动 Single
   登录。管理员还可以单击“测试 SAML 登录”
   Google 管理控制台中的应用程序页面。
5. 确认之前用户已添加到预期的模态工作区中
   启用“需要 SSO”。

已经拥有具有相同电子邮件地址的 Modal 帐户的用户会收到一封电子邮件
连接它。连接会将他们从其他工作区中删除。

## SP 发起的 SSO

登录过程从https://modal.com/login/sso开始

1. 在输入框中输入您的工作区名称
2. 点击“继续使用 SSO”以通过 Google Workspace 进行身份验证

## 故障排除

### Google 验证用户身份后登录失败

确认属性映射包含`email`、`firstName`和
`lastName` 具有如上所示的确切大小写，并且受影响的
用户在 Google Workspace 中拥有名字、姓氏和主要电子邮件地址。

### Google 证书续订后登录停止工作

Modal 读取您上传的元数据文件，因此它不会拾取所做的更改
在 Google Workspace 中。在轮换应用程序的 SAML 证书后
Google 管理控制台，再次下载元数据文件并将其上传为
步骤 4 中描述。