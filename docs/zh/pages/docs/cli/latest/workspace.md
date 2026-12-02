<!-- modal-docs: machine-translated zh-CN from English source -->

#`modal workspace`

与当前模态工作区交互。

工作区是拥有您的 Modal 资源的顶级帐户。使用这些命令
管理工作区级别的设置，例如代理令牌。

**用法**：

```shell
modal workspace [OPTIONS] COMMAND [ARGS]...
```

**选项**：

* `--help`：显示此消息并退出。

**命令**：

* `audit-logs`：将工作区审核日志显示为 JSON（默认）或 CSV。
* `member-tokens`：管理会员 API 令牌。
* `members`：查看当前Workspace的成员。
* `proxy-tokens`：管理当前Workspace的代理代币。
* `service-users`：管理服务用户。
* `settings`：管理工作区设置。## `modal workspace audit-logs`

将当前工作区的审核日志显示为换行符分隔的 JSON（默认）或 CSV。

默认情况下，此命令打印过去 7 天内最新的 100 个事件。有了`--since`，它
打印范围内的每个事件，最早的事件在前。范围不能超过 7 天。

每行包含一个完整的事件，包括元数据，以及毫秒精度的 UTC 时间戳。

使用`--count`计数需要`--since`指定时间范围的开始。

示例：

```bash
# Newest 100 events
modal workspace audit-logs

# Every deploy or stop in the last 2 days
modal workspace audit-logs -q 'action:(app.deploy OR app.stop)' --since 2d

# Every field of each event, one JSON object per line
modal workspace audit-logs --since 1d

# Export every event in the last day as CSV
modal workspace audit-logs --since 1d --csv > audit.csv

# How many secrets were created in the last 7 days
modal workspace audit-logs -q 'action:secret.create' --since 7d --count
```

**用法**：

```shell
modal workspace audit-logs [OPTIONS]
```

**选项**：

* `-q, --query TEXT`：使用审核日志搜索语法过滤事件。参见https://modal.com/docs/guide/audit-logs#filtering
* `--since TEXT`：时间范围的开始。接受 ISO 8601 日期时间或相对时间，例如“1d”（1 天前）、“2h”、“30m”。
* `--until TEXT`：时间范围结束；接受与 --since 相同的参数类型。
* `-n, --limit INTEGER`：显示范围内最新的N个事件。
* `--count`：打印匹配事件的数量；需要--since。
* `--csv`：输出 CSV，而不是换行符分隔的 JSON。
* `--help`：显示此消息并退出。

## `modal workspace member-tokens`

管理会员 API 令牌。

所有成员令牌都与工作区的唯一成员相关联。任何使用 Modal 的请求令牌被验证为关联的成员（因此，受以下权限的约束）
已分配给特定成员）。工作区所有者和管理员可以使用 [`modal environment roles update`](https://modal.com/docs/cli/latest/environment#modal-environment-roles-update)
以编程方式更新这些权限。

此 CLI 允许用户列出和删除与自己关联的令牌。工作区所有者
经理可以列出其工作区中的所有令牌，并可以删除其中任何令牌。

**用法**：

```shell
modal workspace member-tokens [OPTIONS] COMMAND [ARGS]...
```

**选项**：

* `--help`：显示此消息并退出。

**命令**：

* `delete`：删除该工作空间中的成员令牌。
* `disable`：禁用此工作区中的成员令牌。
* `enable`：在此工作空间中启用成员令牌。
* `list`：列出工作区中的成员代币。

### `modal workspace member-tokens delete`

删除此工作区中的成员令牌。

请注意，此操作是不可逆转的。这将立即使目标代币失效，并将
使他们无法通过 Modal 进行身份验证。

```bash
# Delete the token with ID `ak-REDACTED`
modal workspace member-tokens delete ak-REDACTED

# Delete multiple tokens
modal workspace member-tokens delete ak-REDACTED ak-REDACTED
```

**用法**：

```shell
modal workspace member-tokens delete [OPTIONS] [TOKEN_IDS]...
```

**选项**：

* `--allow-missing`：如果任何指定的标记不存在，则不会出错。
* `-y, --yes`：运行时不暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace member-tokens disable`

在此工作区中禁用成员令牌。

禁用的令牌不能用于通过 Modal 进行身份验证。不过可以重新启用在任何时候使用[`modal workspace member-tokens enable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-enable)。

您可以传递 `--all` 选项来禁用您创建的所有令牌。如果您是经理
或以上，这将禁用您工作区中的所有令牌。

示例：

```bash
modal workspace member-tokens disable ak-REDACTED

# Disable multiple tokens simultaneously
modal workspace member-tokens disable ak-REDACTED ak-REDACTED

# Disable everything you have access to
modal workspace member-tokens disable --all
```

另请参阅：
\- [`modal workspace member-tokens enable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-enable)
\- [`Workspace.member_tokens.disable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensdisable)。
SDK 相当于此命令。

**用法**：

```shell
modal workspace member-tokens disable [OPTIONS] [TOKEN_IDS]...
```

**选项**：

* `--all`：禁用您有权访问的所有令牌。
* `-y, --yes`：运行时不暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace member-tokens enable`

在此工作区中启用成员令牌。

这是与禁用令牌相反的操作 - 给定禁用令牌，此命令将
重新启用它，允许它通过 Modal 进行身份验证。

示例：

```bash
modal workspace member-tokens enable ak-REDACTED

# Enable multiple tokens simultaneously
modal workspace member-tokens enable ak-REDACTED ak-REDACTED
```

另请参阅：
\- [`modal workspace member-tokens disable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-disable)
\- [`Workspace.member_tokens.enable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensenable):
SDK 相当于此命令。

**用法**：

```shell
modal workspace member-tokens enable [OPTIONS] [TOKEN_IDS]...
```

**选项**：

* `-y, --yes`：运行时无需暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace member-tokens list`

列出工作区中的成员令牌。工作区管理员和所有者可以看到工作区中的所有令牌
工作区。

```bash
modal workspace member-tokens list

# Show list in JSON format:
modal workspace member-tokens list --json
```

**用法**：

```shell
modal workspace member-tokens list [OPTIONS]
```

**选项**：

* `--json`：输出为 JSON。
* `--help`：显示此消息并退出。

## `modal workspace members`

查看当前工作区的成员。

**用法**：

```shell
modal workspace members [OPTIONS] COMMAND [ARGS]...
```

**选项**：* `--help`：显示此消息并退出。

**命令**：

* `list`：列出当前Workspace的成员。

### `modal workspace members list`

列出当前工作区的成员。

**用法**：

```shell
modal workspace members list [OPTIONS]
```

**选项**：

* `--json`
* `--help`：显示此消息并退出。

## `modal workspace proxy-tokens`

管理当前工作区的代理令牌。

代理令牌为模态端点、服务器和 Web 功能提供身份验证。

代理令牌和秘密分别具有 `wk-` 和 `ws-` 前缀。他们不能是
与 API 令牌（使用 `ak-` 和 `as-` 前缀）互换。

代理令牌作为请求标头传递，或者作为密钥/秘密对：
```
Modal-Key: wk-123
Modal-Secret: ws-456
```

或者作为单个不记名令牌：

```
Authorization: Bearer wk-123.ws-456
```

请参阅https://modal.com/docs/guide/webhook-proxy-auth了解更多信息。

在启用 RBAC 的工作区中，令牌的范围仅限于特定环境；
使用 `allow` 和 `revoke` 命令来管理环境关联。

**用法**：

```shell
modal workspace proxy-tokens [OPTIONS] COMMAND [ARGS]...
```

**选项**：

* `--help`：显示此消息并退出。

**命令**：

* `allow`：允许代理令牌对环境进行身份验证。
* `create`：在当前工作空间中创建代理令牌。
* `delete`：从当前工作空间中删除代理令牌。
* `list`：列出当前Workspace的代理代币。* `revoke`：撤销代理令牌对环境的访问权限。
* `update`：更新当前工作区中的代理令牌。

### `modal workspace proxy-tokens allow`

允许代理令牌对环境进行身份验证。

示例：

```
modal workspace proxy-tokens allow wk-123 prod
```

**用法**：

```shell
modal workspace proxy-tokens allow [OPTIONS] TOKEN_ID ENVIRONMENT_NAME
```

**选项**：

* `--help`：显示此消息并退出。

### `modal workspace proxy-tokens create`

在当前工作区中创建代理令牌。

新令牌的 ID 和密钥将打印到 stdout。秘密只是
在创建时显示，以后无法检索。

示例：

```
modal workspace proxy-tokens create --name production-webhooks
modal workspace proxy-tokens create --json
```

**用法**：

```shell
modal workspace proxy-tokens create [OPTIONS]
```

**选项**：

* `--name TEXT`：帮助识别令牌的名称。
* `--json`
* `--help`：显示此消息并退出。

### `modal workspace proxy-tokens delete`
从当前工作区中删除代理令牌。

示例：

```
modal workspace proxy-tokens delete wk-123
```

**用法**：

```shell
modal workspace proxy-tokens delete [OPTIONS] TOKEN_ID
```

**选项**：

* `-y, --yes`：运行时不暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace proxy-tokens list`

列出当前工作区的代理令牌。

示例：

```
modal workspace proxy-tokens list
modal workspace proxy-tokens list --environment prod
modal workspace proxy-tokens list --json
```

**用法**：

```shell
modal workspace proxy-tokens list [OPTIONS]
```

**选项**：

* `-e, --environment TEXT`：仅列出与此环境相关的令牌。省略时列出所有标记。
* `--json`
* `--help`：显示此消息并退出。

### `modal workspace proxy-tokens revoke`

撤销代理令牌对环境的访问权限。

示例：

```
modal workspace proxy-tokens revoke wk-123 prod
```

**用法**：

```shell
modal workspace proxy-tokens revoke [OPTIONS] TOKEN_ID ENVIRONMENT_NAME
```

**选项**：* `--help`：显示此消息并退出。

### `modal workspace proxy-tokens update`

更新当前工作区中的代理令牌。

可以更新以下设置：

* `name`：帮助识别令牌的名称。传递一个空值将其删除。

示例：

```
modal workspace proxy-tokens update wk-123 name production-webhooks
```

**用法**：

```shell
modal workspace proxy-tokens update [OPTIONS] TOKEN_ID SETTING VALUE
```

**选项**：

* `--help`：显示此消息并退出。

## `modal workspace service-users`

管理服务用户。必须是工作区经理或所有者。

服务用户是允许自动化系统与 Modal 交互的编程帐户。他们是
非常适合 CI/CD 管道、自动化部署和其他需要身份验证的工作流程。
服务用户凭据通常作为环境变量提供给进程：

```
export MODAL_TOKEN_ID=your-token-id
export MODAL_TOKEN_SECRET=your-token-secret
```

新创建的服务用户默认没有权限。为了与特定的人进行交互
环境、服务用户必须被授予明确的权限。

请参阅https://modal.com/docs/guide/service-users了解更多信息。

**用法**：

```shell
modal workspace service-users [OPTIONS] COMMAND [ARGS]...
```

**选项**：

* `--help`：显示此消息并退出。

**命令**：

* `create`：在此工作区中创建服务用户。
* `delete`：删除此工作空间中的服务用户。
* `info`：检查此工作区中的服务用户。* `list`：列出此工作区中的所有服务用户。
* `rotate`：轮换指定服务用户的凭据。
* `set-role`：更新服务用户在特定环境中的角色。

### `modal workspace service-users create`

在此工作区中创建服务用户。

为了运行此命令，您必须至少在工作区中拥有管理员级别权限。

默认情况下，服务用户没有权限。显式授予服务用户权限
要与给定环境交互，请使用 [`modal workspace service-users set-role`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-set-role)
或[`modal environment roles update`](https://modal.com/docs/cli/latest/environment#modal-environment-roles-update)。

或者，您还可以通过传递 `--expires-in` 来指定过期窗口。指定后
经过一段时间后，该服务用户的凭据将停止工作。该选项需要一个
正整数值，可选后缀为单位 `s`、`m`、`h` 或 `d`，表示秒，
分别为分钟、小时和天。如果未提供后缀，则该值将解释为
秒。如果未提供 `--expires-in`，则新创建的服务用户的凭据将
永不过期。过期的凭据可以使用[`modal workspace service-users rotate`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-rotate)刷新

示例：

```bash
# Create a Service User named `test-1`, which never expires:
modal workspace service-users create test-1

# Two ways of creating a Service User which is valid for an hour:
modal workspace service-users create test-2 --expires-in 3600
modal workspace service-users create test-3 --expires-in 1h

# Create a Service User which is valid for 1 year, outputting JSON:
modal workspace service-users create test-4 --expires-in 365d --json
```

**用法**：

```shell
modal workspace service-users create [OPTIONS] NAME
```

**选项**：* `--expires-in TEXT`：过期时间。接受整数（解释为秒）以及以 `s`、`m`、`h` 或 `d` 为后缀的值。
* `--json`：输出为 JSON。
* `--help`：显示此消息并退出。

### `modal workspace service-users delete`

删除此工作区中的服务用户。

请注意，此操作是不可逆转的。使用凭据的任何现有进程/脚本
与目标服务用户关联的用户将无法通过 Modal 进行身份验证。

```bash
# Delete the Service User named `test-service-user`
modal workspace service-users delete test-service-user
```

**用法**：

```shell
modal workspace service-users delete [OPTIONS] NAME
```

**选项**：

* `--allow-missing`：如果服务用户不存在，则不会出错。
* `-y, --yes`：运行时不暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace service-users info`

检查此工作区中的服务用户。

示例：
```bash
# Inspect the Service User named `test-service-user`
modal workspace service-users info test-service-user

# Inspect the Service User named `test-service-user-2`, outputting JSON
modal workspace service-users info test-service-user-2 --json
```

**用法**：

```shell
modal workspace service-users info [OPTIONS] NAME
```

**选项**：

* `--json`：输出为 JSON。
* `--help`：显示此消息并退出。

### `modal workspace service-users list`

列出此工作区中的所有服务用户。

为了运行此命令，您必须至少在工作区中拥有管理员级别权限。

示例：

```bash
# List all Service Users with a human-readable output format
modal workspace service-users list

# List all Service Users and return JSON output
modal workspace service-users list --json
```

**用法**：

```shell
modal workspace service-users list [OPTIONS]
```

**选项**：

* `--json`：输出为 JSON。
* `--help`：显示此消息并退出。

### `modal workspace service-users rotate`

轮换指定服务用户的凭据。此操作将创建与服务用户配对的新凭据，同时也会使
任何现有的凭证。就像[`modal workspace service-users create`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-create)，
您可以使用 `--expires-in` 为新凭据提供过期时间。

此外，您可以选择使用 `--grace-period` 提供宽限期。如果指定的话，
任何以前的凭据将在规定的时间内继续有效。

示例：

```bash
# Rotate the credentials for `test-1`
modal workspace service-users rotate test-1

# Two ways of rotating credentials, where both are configured to expire in 1 hour
modal workspace service-users rotate test-2 --expires-in 3600
modal workspace service-users rotate test-3 --expires-in 1h

# Rotate credentials, while leaving the existing credentials active for 1 hour, outputting JSON:
modal workspace service-users rotate test-4 --grace-period 1h --json
```

**用法**：

```shell
modal workspace service-users rotate [OPTIONS] [SERVICE_USER_NAMES]...
```

**选项**：

* `--expires-in TEXT`：新创建的凭据过期之前的时间。接受整数（解释为秒）以及以 `s`、`m`、`h` 或 `d` 为后缀的值。
* `--grace-period TEXT`：现有凭证被撤销之前的宽限期。接受整数（解释为秒）以及以 `s`、`m`、`h` 或 `d` 为后缀的值。
* `--allow-missing`：如果指定的服务用户不存在，则不会出错。
* `--json`：输出为 JSON。
* `-y, --yes`：直接运行，无需暂停确认。
* `--help`：显示此消息并退出。

### `modal workspace service-users set-role`

更新特定环境中服务用户的角色。

示例：

```bash
# Give Contributor access in Environment `main` to Service User `test-service-user`
modal workspace service-users set-role test-service-user main contributor

# Revoke access to Environment `prod` from Service User `test-service-user`
modal workspace service-users set-role test-service-user prod no-access
```

**用法**：

```shell
modal workspace service-users set-role [OPTIONS] SERVICE_USER_NAME ENVIRONMENT_NAME ROLE
```

**选项**：

* `--help`：显示此消息并退出。

## `modal workspace settings`管理工作区设置。必须是工作区经理或所有者。

**用法**：

```shell
modal workspace settings [OPTIONS] COMMAND [ARGS]...
```

**选项**：

* `--help`：显示此消息并退出。

**命令**：

* `list`：查看工作区的当前设置。
* `set`：更新工作区设置。

### `modal workspace settings list`

查看工作区的当前设置。

**用法**：

```shell
modal workspace settings list [OPTIONS]
```

**选项**：

* `--json`
* `--help`：显示此消息并退出。

### `modal workspace settings set`

更新工作区设置。必须是工作区经理或所有者。

可以更新以下设置：

* `image-builder-version`：映像生成器版本决定了我们的基础映像中包含的软件。
* `default-environment`：当 SDK 或 CLI 方法中省略环境时使用的默认环境。

用途：

* `modal workspace settings set image-builder-version 2025.06`
* `modal workspace settings set default-environment main`

**用法**：

```shell
modal workspace settings set [OPTIONS] SETTING VALUE
```

**选项**：

* `--help`：显示此消息并退出。