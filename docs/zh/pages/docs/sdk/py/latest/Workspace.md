<!-- modal-docs: machine-translated zh-CN from English source -->

# 工作区

```python
class Workspace(modal.object.Object)
```

## 水合物

```python
hydrate(self, client=None)
```

将本地对象与其在 Modal 服务器上的标识同步。

很少需要显式调用此方法，因为大多数操作
需要时会懒洋洋地补充水分。主要用例是当您需要时
访问对象元数据，例如其 ID。

*在 v0.72.39 中添加*：此方法取代了已弃用的 `.resolve()` 方法。

## 姓名

```python
name(self)
```

## 成员

```python
members: WorkspaceMembersManager
```

具有管理工作空间成员身份的方法的命名空间。

### 成员.list

```python
list(self)
```

返回工作区的成员。

**示例：**

```python notest
members = modal.Workspace.from_context().members.list()
print([m.name for m in members])
```

## 审核\_日志

```python
audit_logs: WorkspaceAuditLogsManager
```用于读取[工作空间审计日志](https://modal.com/docs/guide/audit-logs)的命名空间。

### 审计\_logs.fetch

```python
fetch(self, query="", *, since=None, until=None, limit=None)
```

获取工作区的审核事件，最早的在前。

审核事件记录更改工作区状态的敏感操作：谁做了
什么、何时、到哪个资源以及从哪里。阅读它们需要企业
计划和工作区所有者或管理员角色，或者授予审核日志的角色
读取访问权限。更多请参见【指南】(https://modal.com/docs/guide/audit-logs)
信息。

不带参数，返回过去7天内最新100个事件，
按最旧的顺序排列。该窗口中事件少于 100 个的工作区
仅返回那些事件。
没有时区的 `since` 或 `until` 日期时间被视为当地时间。范围
其间受服务器限制，目前为 7 天。

**参数**

<Parameter name="query" type="str" defaultValue="&quot;&quot;" description="Query selecting which events to return, e.g. ⟦T59⟧. Defaults to an empty string, which matches all events. See the query guide [here](https://modal.com/docs/guide/audit-logs#filtering)." />
<Parameter name="since" type="datetime | None" defaultValue="None" description="Inclusive start time. Defaults to seven days before ⟦T60⟧." />
<Parameter name="until" type="datetime | None" defaultValue="None" description="Exclusive end time. Defaults to now." />
<Parameter name="limit" type="int | None" defaultValue="None" description="Return the newest ⟦T61⟧ matching events in the interval; must be positive if provided. Defaults to 100 when ⟦T62⟧ is omitted, or no limit (every event in the interval) when ⟦T63⟧ is provided." />

**使用**

```python notest
from datetime import datetime, timezone, UTC

ws = modal.Workspace.from_context()
latest_events = list(ws.audit_logs.fetch())  # defaults to latest 100 from past week
latest_500_events = list(ws.audit_logs.fetch(limit=500))  # latest 500 from past week

# latest 100 environment creations from past week, excluding failed attempts
environment_creation_events = list(ws.audit_logs.fetch("action:environment.create -status:failure"))

# latest 100 environment creations or deletions from past week
environment_change_events = list(ws.audit_logs.fetch("action:(environment.create OR environment.delete)"))

# return every event in range
start = datetime(2026, 10, 1, tzinfo=UTC)
end = datetime(2026, 10, 8, tzinfo=UTC)
first_week_of_october_events = list(ws.audit_logs.fetch(since=start, until=end))
```

### 审计\_logs.count

```python
count(self, query="", *, since, until=None)
```

统计工作区的审核事件。

审核事件记录更改工作区状态的敏感操作：谁做了
什么、何时、到哪个资源以及从哪里。阅读它们需要企业
计划和工作区所有者或管理员角色，或者授予审核日志的角色
读取访问权限。更多详情请参阅【指南】(https://modal.com/docs/guide/audit-logs)
信息。需要显式的`since`来选择时间范围的开始。

没有时区的 `since` 或 `until` 日期时间被视为当地时间。范围
其间受服务器限制，目前为 7 天。

**参数**

<Parameter name="query" type="str" defaultValue="&quot;&quot;" description="Query selecting which events to return, e.g. ⟦T67⟧. Defaults to an empty string, which matches all events. See the query guide [here](https://modal.com/docs/guide/audit-logs#filtering)." />
<Parameter name="since" type="datetime" description="Inclusive start time (required)." />
<Parameter name="until" type="datetime | None" defaultValue="None" description="Exclusive end time. Defaults to now." />

**使用**

```python notest
from datetime import datetime, timedelta, timezone, UTC

ws = modal.Workspace.from_context()
start = datetime.now(UTC) - timedelta(days=7)
past_week_count = ws.audit_logs.count(since=start)

# environments created or deleted in the past week
environment_change_count = ws.audit_logs.count(
    "action:(environment.create OR environment.delete)", since=start
)

start = datetime(2026, 10, 1, tzinfo=UTC)
end = datetime(2026, 10, 8, tzinfo=UTC)
first_week_of_october_count = ws.audit_logs.count(since=start, until=end)
```

## 来自\_context

```python
from_context(*, client=None)
```

查找与当前上下文关联的工作区。

这将返回活动模态凭据进行身份验证的工作空间
（即您的活动配置文件或 `MODAL_TOKEN_ID` / `MODAL_TOKEN_SECRET` 环境
变量）。如果在 Modal 容器内调用，它将返回该容器所在的工作区
容器正在运行。
## 计费

```python
billing: WorkspaceBillingManager
```

Workspace 计费 API 的命名空间。

### 计费费率

```python
rates(self)
```

返回给定工作区的当前定价率。

**退货**

包含成本值的单个映射。所有值均报告为 `decimal.Decimal`s。

### 账单.报告

```python
report(self, *, start, end=None, resolution="d", tag_names=None)
```

返回所有工作区使用情况的成本报告，按对象和时间细分。

**参数**

<Parameter name="start" type="datetime" description="Start of the report, inclusive and rounded to the beginning of the interval. Must be in UTC or timezone-naive (interpreted as UTC)." />
<Parameter name="end" type="datetime | None" defaultValue="None" description="End of the report, exclusive. Must be in UTC or timezone-naive. Partial final intervals will be excluded from the report." />
<Parameter name="resolution" type="str" defaultValue="&quot;d&quot;" description="Resolution, e.g. &quot;d&quot; for daily or &quot;h&quot; for hourly." />
<Parameter name="tag_names" type="list[str] | None" defaultValue="None" description="List of tag names; each row will include the tag name and value in use for that object during the relevant time interval. Pass ⟦T71⟧ to include all tags in the report." />

**退货**

`BillingReportItem` 数据类列表。每个项目报告的成本归因于
给定时间间隔内的特定 Modal 对象。成本进一步细分为生成它的资源类型（例如 CPU、内存、特定 GPU 使用情况）。请注意
细目中包含的具体资源类型可能会根据 Modal 的变化而变化
计费模式不断演变。

**另见**

* [`modal billing report`](https://modal.com/docs/cli/latest/billing#modal-billing-report):
  工作区报告 CLI，具有围绕相对时间范围查询的便利功能
  和 JSON/CSV 输出。
* [`Environment.billing.report()`](https://modal.com/docs/sdk/py/latest/Environment#billingreport):
  仅限于特定环境的类似报告 API。

### 账单.摘要

```python
summary(self, cycle=None)
```

返回由 `cycle` 确定的单个计费周期内工作区成本的摘要

**参数**

<Parameter name="cycle" type="str | datetime | None" defaultValue="None" description="Start of the summary, inclusive. Must be the first of a month, and must be in UTC or timezone-naive (interpreted as UTC). If provided as a string, it must either be formatted as an ISO 8601 month (YYYY-MM), or must be one of the convenience spellings &quot;this month&quot; or &quot;last month&quot;. If not provided, ⟦T76⟧ defaults to the first of the current month (in which case a summary is generated for the current billing cycle)." />

**退货**

包含以下字段的单个`WorkspaceBillingSummary`数据类：
* `metered_cost` 代表调整前的成本，
* `billed_cost` 代表实际开具发票的成本，包括所有调整，
* `adjustments` 包含弥补差异的调整细目
  `metered_cost` 和 `billed_cost` 之间。这可以包括免费数量的折扣
  存储、由于计划积分而进行的调整等。其确切密钥取决于
  随着 Modal 计费模式的发展而变化。
* `metered_cost_breakdown` 包含按 Modal 资源划分的成本明细
  产生它的。确切的键可能会随着 Modal 的计费而变化
  模型不断发展。所有值均报告为 `decimal.Decimal`s。

**另见**

* [`modal billing summary`](https://modal.com/docs/cli/latest/billing#modal-billing-summary):
  工作区摘要 CLI，具有围绕相对时间范围查询的便利功能。
* [`Environment.billing.summary()`](https://modal.com/docs/sdk/py/latest/Environment#billingsummary):
  仅限于特定环境的类似摘要 API。

## 代理\_tokens

```python
proxy_tokens: WorkspaceProxyTokenManager
```

具有用于管理工作空间中代理令牌的方法的命名空间。

有关代理令牌的更多信息，请参阅[指南](https://modal.com/docs/guide/webhook-proxy-auth)。

### proxy\_tokens.create

```python
create(self, name="")
```

为工作区创建新的代理令牌。

**参数**

<Parameter name="name" type="str" defaultValue="&quot;&quot;" description="An optional name to help identify the token." />

**使用**

```python notest
token = modal.Workspace.from_context().proxy_tokens.create(name="production-webhooks")
print(token.token_id, token.token_secret)
```

### proxy\_tokens.update

```python
update(self, proxy_token_id, *, name)
```

更新工作区中的代理令牌。
空名称会删除令牌的名称。

**参数**

<Parameter name="proxy_token_id" type="str" description="The token ID (⟦T87⟧) to update." />
<Parameter name="name" type="str" description="The updated name for the token." />

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.proxy_tokens.update(token_id, name="production-webhooks")
```

### proxy\_tokens.list

```python
list(self, environment_name=None)
```

列出工作区中的代理令牌。

**参数**

<Parameter name="environment_name" type="Optional[str]" defaultValue="None" description="When provided, list only the tokens associated with this environment." />

**使用**

```python notest
ws = modal.Workspace.from_context()

# List all proxy tokens in the Workspace
tokens = ws.proxy_tokens.list()
print([t.token_id for t in tokens])

# List only the proxy tokens associated with a specific Environment
env_tokens = ws.proxy_tokens.list(environment_name="prod")
```

### proxy\_tokens.allow

```python
allow(self, proxy_token_id, environment_name)
```

允许代理令牌对给定环境的请求进行身份验证。

**参数**

<Parameter name="proxy_token_id" type="str" description="The token ID (⟦T88⟧) to operate on." />
<Parameter name="environment_name" type="str" description="The name of the environment to allow access to." />

**使用**

```python notest
ws = modal.Workspace.from_context()
token = ws.proxy_tokens.create()
ws.proxy_tokens.allow(token.token_id, "prod")
```

### proxy\_tokens.revoke

```python
revoke(self, proxy_token_id, environment_name)
```

撤销代理令牌对给定环境的访问权限。

代理令牌不会被删除，它将继续对任何请求进行身份验证
与其关联的其他环境。**参数**

<Parameter name="proxy_token_id" type="str" description="The token ID (⟦T89⟧) to operate on." />
<Parameter name="environment_name" type="str" description="The name of the environment to revoke access from." />

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.proxy_tokens.revoke(token_id, "prod")
```

### proxy\_tokens.delete

```python
delete(self, proxy_token_id)
```

从工作区中删除代理令牌。

这无法恢复。当前使用该代币的任何客户将立即
失去对关联资源的访问。

**参数**

<Parameter name="proxy_token_id" type="str" description="The token ID (⟦T90⟧) to delete." />

**使用**

```python notest
modal.Workspace.from_context().proxy_tokens.delete(token_id)
```

## 设置

```python
settings: WorkspaceSettingsManager
```

工作区设置 API 的命名空间。

### 设置.list

```python
list(self)
```

返回当前工作区设置。

**退货**

`WorkspaceSettings` 数据类。

### 设置.set

```python
set(self, name, value)
```

将工作区设置设置为新值。必须是工作区经理或所有者。

可以更新以下设置：
* 镜像构建器版本：镜像构建器版本决定了我们的基础镜像中包含的软件。
* default-environment：当 SDK 或 CLI 方法中省略环境时的默认环境。

**参数**

<Parameter name="name" type="str" description="The name of the setting." />
<Parameter name="value" type="str" description="The new value of the setting." />

**使用**

```python notest
modal.Workspace.from_context().settings.set("default-environment", "dev")
```

## 服务\_用户

```python
service_users: WorkspaceServiceUserManager
```

用于管理工作空间中的服务用户的命名空间。

有关服务的更多信息，请参阅[指南](https://modal.com/docs/guide/service-users)
用户。

### 服务\_users.create

```python
create(self, name, *, expires_in)
```

在当前工作区中创建新的服务用户。要调用此功能，您需要拥有工作区的管理员权限。

**参数**

<Parameter name="name" type="str" description="The name of the new Service User. Must consistent only of alphanumeric, &#x27;-&#x27;, or &#x27;_&#x27; characters." />
<Parameter name="expires_in" type="int | None" description="An expiration time, in seconds, after which the token will stop working. If ⟦T92⟧, the token will never expire." />

**退货**

包含服务用户凭证的`TokenData`数据类。请注意，这
这是您唯一能够查看这些凭据的时间。

**使用**

```python notest
ws = modal.Workspace.from_context()

# Creates a Service User named "test-service-user", whose credentials expire after one year.
service_user_token_data = ws.service_users.create(
    "test-service-user",
    expires_in=datetime.timedelta(days=365).total_seconds(),
)
```

### 服务\_users.set\_role

```python
set_role(self, service_user_name, environment_name, *, role)
```

设置环境中指定服务用户的角色。

要调用此功能，您需要拥有工作区的管理员权限。

**参数**

<Parameter name="service_user_name" type="str" description="The name of the Service User." />
<Parameter name="environment_name" type="str" description="The name of the Environment to which the Service User&#x27;s new role will apply." />
<Parameter name="role" type="str" description="The access level to grant this Service User." />

**使用**

```python notest
ws = modal.Workspace.from_context()
# Grants Service User "test-service-user" the Viewer role in Environment "production"
ws.service_users.set_role("test-service-user", "production", role="viewer")

# Revokes access to "production" from Service User "test-service-user"
ws.service_users.set_role("test-service-user", "production", role="no-access")
```

### 服务\_users.info

```python
info(self, name)
```

获取有关特定服务用户的信息。

**参数**

<Parameter name="name" type="str" description="The name of the Service User to introspect." />

**退货**
包含服务用户信息的`ServiceUserInfo`数据类。

**使用**

```python notest
ws = modal.Workspace.from_context()
service_user = ws.service_users.info("test-service-user")
```

### 服务\_users.rotate

```python
rotate(self, *names, grace_period, expires_in, allow_missing=False)
```

轮换与指定服务用户关联的凭证。

此函数接受多个服务用户名，这对于批量令牌轮换很有用
操作。旋转是不可逆的。

**参数**

<Parameter name="*names" type="str" description="The name(s) of any Service Users whose credentials you wish to rotate." />
<Parameter name="grace_period" type="int | None" description="A grace period, in seconds, during which any existing credentials will continue to be able to authenticate with Modal. Pass ⟦T95⟧ or ⟦T96⟧ to immediately revoke any existing credentials." />
<Parameter name="expires_in" type="int | None" description="An expiration time, in seconds, after which the newly created token will stop working. If ⟦T97⟧, the new token will never expire." />
<Parameter name="allow_missing" type="bool" defaultValue="False" description="If ⟦T98⟧, do not throw an exception if any of the Service User(s) do not exist." />

**退货**

将服务用户名映射到`TokenData`数据类的字典，包含新的
为相应的服务用户创建了凭据。请注意，这是唯一一次您将能够查看这些凭据。

**使用**

```python notest
ws = modal.Workspace.from_context()

# Rotates the credentials for a Service User named "test-service-user" with no grace period
service_user_token_data = ws.service_users.rotate(
    "test-service-user",
    grace_period=None,
    expires_in=datetime.timedelta(days=365).total_seconds(),
)
new_token_data = service_user_token_data["test-service-user"]

# Rotates the credentials for several Service Users at once, with a grace period of 10 minutes
service_user_token_data = ws.service_users.rotate(
    "user-1",
    "user-2",
    "user-3",
    grace_period=datetime.timedelta(minutes=10).total_seconds(),
    expires_in=datetime.timedelta(days=1).total_seconds(),
)
for name, token_data in service_user_token_data.items():
    print(name, token_data)
```

### 服务\_users.list

```python
list(self)
```

列出当前工作区中的所有服务用户。

**退货**

`ServiceUserInfo` 数据类列表。

**使用**

```python notest
ws = modal.Workspace.from_context()
for service_user in ws.service_users.list():
    print(service_user.name)
```

### 服务\_users.delete

```python
delete(self, name, *, allow_missing=False)
```

永久删除服务用户。

**参数**

<Parameter name="name" type="str" description="The name of the Service User to delete." />
<Parameter name="allow_missing" type="bool" defaultValue="False" description="If ⟦T101⟧, do not throw an exception if the Service User does not exist." />

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.service_users.delete("test-service-user")
```

## 成员\_令牌

```python
member_tokens: WorkspaceMemberTokenManager
```

用于管理工作空间中的成员 API 令牌的命名空间。

```python
__init__(self, workspace)
```

### 成员\_tokens.disable

```python
disable(self, *token_ids)
```

禁用指定工作区中的成员令牌。

如果您是工作区管理员或所有者，您可以使用此方法禁用工作区中的任何令牌
工作区。否则，您只能禁用您创建的令牌。禁用的令牌不能
用于通过 Modal 进行身份验证，但可以随时重新启用。

**参数**

<Parameter name="*token_ids" type="str" description="The ID(s) of any tokens you want to disable." />

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.member_tokens.disable("ak-REDACTED", "ak-REDACTED")
```

**另见**

* [`Workspace.member_tokens.enable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensenable):
  重新启用已禁用令牌的功能，以便可以再次使用它。
* [`modal workspace member-tokens disable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-disable)
  与此功能等效的命令行。

### 成员\_tokens.enable

```python
enable(self, *token_ids)
```

重新启用指定工作区中已禁用的成员令牌。

如果您是工作区管理员或所有者，您可以使用此方法启用工作区中的任何令牌工作区。否则，您只能启用您创建的令牌。

**参数**

<Parameter name="*token_ids" type="str" description="The ID(s) of any tokens you want to enable." />

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.member_tokens.enable("ak-REDACTED", "ak-REDACTED")
```

**另见**

* [`Workspace.member_tokens.disable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensdisable)。
  禁用令牌的函数，以便它不能用于通过 Modal 进行身份验证。
* [`modal workspace member-tokens enable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-enable)
  与此功能等效的命令行。

### 成员\_tokens.delete

```python
delete(self, *token_ids, allow_missing=False)
```

删除指定工作区中的成员令牌。

如果您是工作区管理员或所有者，您可以使用此方法删除工作区中的任何令牌
工作区。否则，您只能删除您创建的成员令牌。

**参数**

<Parameter name="*token_ids" type="str" description="The ID(s) of the token(s) you would like to delete." />
<Parameter name="allow_missing" type="bool" defaultValue="False" description="If ⟦T106⟧, do not throw an exception if some of the tokens do not exist." />

**退货**
已成功删除的令牌的列表。

**使用**

```python notest
ws = modal.Workspace.from_context()
ws.member_tokens.delete("ak-REDACTED", "ak-REDACTED")
```

### 成员\_tokens.list

```python
list(self)
```

列出指定工作区中的成员令牌。

如果您是此工作区的经理或所有者，此方法将返回所有工作区的列表
工作区中的成员令牌。否则，该方法只会返回您拥有的Token
创建的。

**退货**

`MemberTokenInfo` 数据类列表。

**使用**

```python notest
ws = modal.Workspace.from_context()
for member_token in ws.member_tokens.list():
    print(member_token)
```