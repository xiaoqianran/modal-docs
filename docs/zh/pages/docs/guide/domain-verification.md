<!-- modal-docs: machine-translated zh-CN from English source -->

# 域名验证

域验证确认您的组织控制电子邮件域，
比如`example.com`。之前通过发布 DNS TXT 记录来验证您的域
为您的工作区配置 SSO 或 [SCIM](/docs/guide/scim)。

## 先决条件

* 工作区中的工作区所有者或工作区管理员角色
* 访问管理域的 DNS 记录

## 验证域

验证您的用户登录时使用的每个电子邮件域。经过验证的域不会
覆盖其子域，因此将`eu.example.com`与`example.com`分开验证。

1. 打开[身份和配置](/settings/workspace-management/identity-and-provisioning)
   工作区设置中的页面。

2. 在 **已验证的域** 部分中，单击 **添加域** 并输入
   域。

3. 通过您的 DNS 提供商，添加对话框中显示的 TXT 记录：

   |类型 |名称 |价值|
   | ---- | ------------------------------------------------ | ---------------------------------- |
   |文本 | `_modal-identity-challenge.<domain>` | `modal=<workspace-id>` |

   该对话框显示您的工作区的确切名称和值。

4. 单击**验证域**。 DNS 更改通常需要几分钟时间
   传播，但最多可能需要 48 小时。
如果 Modal 还找不到该记录，请点击**稍后验证**。该域名保留在
该列表为 **待验证**。展开其行以查看 TXT 记录，并且
单击**刷新 DNS 记录**再次检查。

一旦 Modal 找到记录，域的状态就会更改为**已验证**。
验证是一次性检查：Modal 不会再次查找记录，因此您
域名验证通过后可以删除TXT记录。

## SSO 和 SCIM 设置

您需要至少一个经过验证的域，然后才能将您的工作区链接到
用于 SSO 的身份提供商 (IdP) 或生成 SCIM 令牌。直到那时，
身份和身份验证中的 **单点登录 (SSO)** 和 **SCIM 令牌** 部分
配置页面要求您验证域。

## 配置用户

您的 IdP 只能添加电子邮件地址位于您的工作区之一的用户
已验证的域。配置用户时，Modal 检查电子邮件域：

* 当您的 IdP 通过 SCIM 创建或重新添加用户时
* 当用户首次通过 SSO 登录时并且
  [即时帐户配置](/docs/guide/saml-sso#supported-features)
  将它们添加到工作区

Modal 不会在用户每次登录时检查域。

## 删除域名
打开 **已验证的域** 列表中域旁边的菜单，然后选择
**删除域**。您的 IdP 无法再向用户提供该电子邮件
域，但已经在您的工作区中的用户可以通过以下方式继续登录
单点登录。要重新添加域名，您需要再次验证。

## 故障排除

### Modal找不到TXT记录

* 等待几分钟，然后单击域旁边的 **刷新 DNS 记录**。
* 某些 DNS 提供商会自动将您的域名添加到记录名称中。如果你的
  确实如此，只需输入 `_modal-identity-challenge` 作为名称。否则，
  记录发布于`_modal-identity-challenge.example.com.example.com`。
* 完全按照对话框中显示的值输入值，不要有多余的空格或
  报价。

要检查已发布的内容，请运行：

```bash
dig +short TXT _modal-identity-challenge.example.com
```

输出应包含您的记录的值。

### 其他问题

如果您对域名验证有任何问题或疑问，请联系
通过 [Slack](/slack) 或发送电子邮件至 <support@modal.com>。