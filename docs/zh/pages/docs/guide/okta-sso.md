<!-- modal-docs: machine-translated zh-CN from English source -->

# 奥克塔单点登录

<Callout variant="gated-feature">
Okta SSO 在 <a href="/pricing">企业计划</a> 上可用。请联系 <a href="mailto:sales@modal.com">sales@modal.com</a> 了解更多信息。
</Callout>

## 先决条件

* 采用 [企业](/定价) 计划的工作区
* 您想要使用 Okta 单点登录 (SSO) 配置的工作区中的工作区所有者或工作区管理员角色
* [已验证的电子邮件域](/docs/guide/domain-verification) 适用于您的 IdP 将配置的用户
* Okta 组织的管理员权限

## 支持的功能

* 身份提供商 (IdP) 发起的 SSO
* 服务提供商 (SP) 发起的 SSO
* 即时账户配置

有关列出的功能的更多信息，请访问
[Okta 术语表](https://help.okta.com/okta_help.htm?type=oie\&id=ext_glossary)。

## 配置

### 在启用“需要 SSO”之前阅读此内容

首先通过 Okta 登录 Modal。 Modal 不会让您启用“需要 SSO”
直到你拥有。

启用“需要 SSO”注销所有成员，并且仅注销登录的成员
然后通过 Okta 就可以访问 Workspace。现有的 API 令牌继续有效
直到您撤销它们为止
[会员 API 令牌](/settings/tokens/member-tokens) 页面。

### 配置步骤

#### 第 1 步：将 Modal 应用添加到 Okta 应用程序

1. 登录您的 Okta 管理仪表板
2. 导航至“应用程序”选项卡，然后单击“浏览应用程序目录”。
   ![Okta 浏览应用程序](../../assets/docs/okta-browse-applications.png)

3. 选择“模态”并单击“完成”。

4. 选择“登录”选项卡并单击“编辑”。
   ![Okta 登录编辑](../../assets/docs/okta-sign-on-edit.png)

5. 在“工作区”字段中输入您的模态工作区名称。您的工作空间
   名称显示在“工作区名称”下
   [身份和配置](/settings/workspace-management/identity-and-provisioning)
   工作区设置中的页面。如果你以后
   [重命名您的工作空间](/docs/guide/workspaces#renaming-a-workspace)，更新
   将此字段更改为新名称。
   ![Okta 添加工作区](../../assets/docs/okta-add-workspace-username.png)

6. 将“默认继电器状态”留空。

#### 步骤 2：将您的工作区链接到 Okta Modal 应用程序

如果您还没有，请[验证域名](/docs/guide/domain-verification)
在链接您的工作区之前。

1. 在 Okta 管理页面上导航到您的应用程序。

2. 从 Okta 管理控制台复制元数据 URL（位于“登录”下方）
   选项卡）。 ![Okta 元数据 url](../../assets/docs/okta-metadata-url.png)
3.登录https://modal.com并打开工作区设置中的[身份和配置](/settings/workspace-management/identity-and-provisioning)页面。

4. 将元数据 URL 粘贴到输入中，然后单击“保存”

#### 步骤 3：分配用户/组并测试集成

1. 在 Okta 管理仪表板上导航回您的 Okta 应用程序。
2. 单击“分配”选项卡并添加适当的人员或组。

![Okta 分配用户](../../assets/docs/okta-assign-people.png)

3. 要测试集成，请以您在上一步中分配的用户之一的身份登录。
4. 单击 Okta 仪表板上的模态应用程序以启动单点登录。

已经拥有具有相同电子邮件地址的 Modal 帐户的用户会收到一封电子邮件
连接它。连接会将他们从其他工作区中删除。

#### 注释

集成使用以下 SAML 属性：

|名称 |价值|
| ---------| -------------- |
|电子邮件 |用户.电子邮件 |
|名字 |用户.名字 |
|姓氏 |用户.姓氏 |

## SP 发起的 SSO

登录流程从https://modal.com/login/sso开始

1. 在输入框中输入您的工作区名称
2. 单击“继续 SSO”以使用 Okta 进行身份验证