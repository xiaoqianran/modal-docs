# `modal workspace`

Interact with the current Modal Workspace.

A Workspace is the top-level account that owns your Modal resources. Use these commands
to manage workspace-level settings such as proxy tokens.

**Usage**:

```shell
modal workspace [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `audit-logs`: Show Workspace audit logs as JSON (default) or CSV.
* `member-tokens`: Manage Member API Tokens.
* `members`: View the members of the current Workspace.
* `proxy-tokens`: Manage the proxy tokens of the current Workspace.
* `service-users`: Manage Service Users.
* `settings`: Manage workspace settings.

## `modal workspace audit-logs`

Show the audit logs of the current Workspace as newline-delimited JSON (default) or CSV.

By default, this command prints the newest 100 events from the last 7 days. With `--since`, it
prints every event in the range, oldest first. The range cannot exceed 7 days.

Each line contains a full event, including metadata, with a UTC timestamp at millisecond precision.

Counting with `--count` requires `--since` to specify the start of the time range.

Examples:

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

**Usage**:

```shell
modal workspace audit-logs [OPTIONS]
```

**Options**:

* `-q, --query TEXT`: Filter events with the audit log search syntax. See https://modal.com/docs/guide/audit-logs#filtering
* `--since TEXT`: Start of time range. Accepts ISO 8601 datetime or relative time, e.g. '1d' (1 day ago), '2h', '30m'.
* `--until TEXT`: End of time range; accepts same argument types as --since.
* `-n, --limit INTEGER`: Show the newest N events in the range.
* `--count`: Print the number of matching events; requires --since.
* `--csv`: Output CSV instead of newline-delimited JSON.
* `--help`: Show this message and exit.

## `modal workspace member-tokens`

Manage Member API Tokens.

All Member Tokens are associated with a unique Member of the Workspace. Any requests to Modal using a
Token are authenticated as the associated Member (and as such, are governed by the permissions that
have been assigned to the specific Member). Workspace Owners and Managers can use [`modal environment roles update`](https://modal.com/docs/cli/latest/environment#modal-environment-roles-update)
to update these permissions programmatically.

This CLI allows users to list and delete the tokens associated to themselves. Workspace Owners
and Managers can list all tokens in their Workspace, and can delete any of them.

**Usage**:

```shell
modal workspace member-tokens [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `delete`: Delete member tokens in this Workspace.
* `disable`: Disable member tokens in this Workspace.
* `enable`: Enable member tokens in this Workspace.
* `list`: List Member Tokens in the Workspace.

### `modal workspace member-tokens delete`

Delete member tokens in this Workspace.

Note that this action is irreversible. This will immediately invalidate the target tokens and will
render them unable to authenticate with Modal.

```bash
# Delete the token with ID `ak-REDACTED`
modal workspace member-tokens delete ak-REDACTED

# Delete multiple tokens
modal workspace member-tokens delete ak-REDACTED ak-REDACTED
```

**Usage**:

```shell
modal workspace member-tokens delete [OPTIONS] [TOKEN_IDS]...
```

**Options**:

* `--allow-missing`: Don't error if any of the specified tokens don't exist.
* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace member-tokens disable`

Disable member tokens in this Workspace.

A token which is disabled cannot be used to authenticate with Modal. However, it can be re-enabled
at any point using [`modal workspace member-tokens enable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-enable).

You can pass the `--all` option to disable all of the tokens you have created. If you are a Manager
or above, this will disable all the tokens in your Workspace.

Examples:

```bash
modal workspace member-tokens disable ak-REDACTED

# Disable multiple tokens simultaneously
modal workspace member-tokens disable ak-REDACTED ak-REDACTED

# Disable everything you have access to
modal workspace member-tokens disable --all
```

See Also:
\- [`modal workspace member-tokens enable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-enable)
\- [`Workspace.member_tokens.disable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensdisable).
The SDK equivalent of this command.

**Usage**:

```shell
modal workspace member-tokens disable [OPTIONS] [TOKEN_IDS]...
```

**Options**:

* `--all`: Disable all tokens you have access to.
* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace member-tokens enable`

Enable member tokens in this Workspace.

This is the opposite operation to disabling a token - given a disabled token, this command will
re-enable it, allowing it to authenticate with Modal.

Examples:

```bash
modal workspace member-tokens enable ak-REDACTED

# Enable multiple tokens simultaneously
modal workspace member-tokens enable ak-REDACTED ak-REDACTED
```

See Also:
\- [`modal workspace member-tokens disable`](https://modal.com/docs/cli/latest/workspace#modal-workspace-member-tokens-disable)
\- [`Workspace.member_tokens.enable()`](https://modal.com/docs/sdk/py/latest/Workspace#member_tokensenable):
The SDK equivalent of this command.

**Usage**:

```shell
modal workspace member-tokens enable [OPTIONS] [TOKEN_IDS]...
```

**Options**:

* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace member-tokens list`

List Member Tokens in the Workspace. Workspace Managers and Owners can see all tokens in the
Workspace.

```bash
modal workspace member-tokens list

# Show list in JSON format:
modal workspace member-tokens list --json
```

**Usage**:

```shell
modal workspace member-tokens list [OPTIONS]
```

**Options**:

* `--json`: Output as JSON.
* `--help`: Show this message and exit.

## `modal workspace members`

View the members of the current Workspace.

**Usage**:

```shell
modal workspace members [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `list`: List the members of the current Workspace.

### `modal workspace members list`

List the members of the current Workspace.

**Usage**:

```shell
modal workspace members list [OPTIONS]
```

**Options**:

* `--json`
* `--help`: Show this message and exit.

## `modal workspace proxy-tokens`

Manage the proxy tokens of the current Workspace.

Proxy tokens provide authentication to Modal Endpoints, Servers, and Web Functions.

Proxy tokens and secrets have `wk-` and `ws-` prefixes, respectively. They cannot be
interchanged with API tokens (which use `ak-` and `as-` prefixes).

Proxy tokens are passed as request headers, either as a key / secret pair:

```
Modal-Key: wk-123
Modal-Secret: ws-456
```

Or as a single Bearer token:

```
Authorization: Bearer wk-123.ws-456
```

See https://modal.com/docs/guide/webhook-proxy-auth for more information.

On workspaces with RBAC enabled, tokens are scoped to specific environments;
use the `allow` and `revoke` commands to manage environment associations.

**Usage**:

```shell
modal workspace proxy-tokens [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `allow`: Allow a proxy token to authenticate to an environment.
* `create`: Create a proxy token in the current Workspace.
* `delete`: Delete a proxy token from the current Workspace.
* `list`: List the proxy tokens of the current Workspace.
* `revoke`: Revoke a proxy token's access to an environment.
* `update`: Update a proxy token in the current Workspace.

### `modal workspace proxy-tokens allow`

Allow a proxy token to authenticate to an environment.

Example:

```
modal workspace proxy-tokens allow wk-123 prod
```

**Usage**:

```shell
modal workspace proxy-tokens allow [OPTIONS] TOKEN_ID ENVIRONMENT_NAME
```

**Options**:

* `--help`: Show this message and exit.

### `modal workspace proxy-tokens create`

Create a proxy token in the current Workspace.

The new token's ID and secret will be printed to stdout. The secret is only
shown at creation time and cannot be retrieved later.

Examples:

```
modal workspace proxy-tokens create --name production-webhooks
modal workspace proxy-tokens create --json
```

**Usage**:

```shell
modal workspace proxy-tokens create [OPTIONS]
```

**Options**:

* `--name TEXT`: Name to help identify the token.
* `--json`
* `--help`: Show this message and exit.

### `modal workspace proxy-tokens delete`

Delete a proxy token from the current Workspace.

Example:

```
modal workspace proxy-tokens delete wk-123
```

**Usage**:

```shell
modal workspace proxy-tokens delete [OPTIONS] TOKEN_ID
```

**Options**:

* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace proxy-tokens list`

List the proxy tokens of the current Workspace.

Examples:

```
modal workspace proxy-tokens list
modal workspace proxy-tokens list --environment prod
modal workspace proxy-tokens list --json
```

**Usage**:

```shell
modal workspace proxy-tokens list [OPTIONS]
```

**Options**:

* `-e, --environment TEXT`: Only list tokens associated with this environment. Lists all tokens when omitted.
* `--json`
* `--help`: Show this message and exit.

### `modal workspace proxy-tokens revoke`

Revoke a proxy token's access to an environment.

Example:

```
modal workspace proxy-tokens revoke wk-123 prod
```

**Usage**:

```shell
modal workspace proxy-tokens revoke [OPTIONS] TOKEN_ID ENVIRONMENT_NAME
```

**Options**:

* `--help`: Show this message and exit.

### `modal workspace proxy-tokens update`

Update a proxy token in the current Workspace.

The following settings can be updated:

* `name`: A name to help identify the token. Pass an empty value to remove it.

Example:

```
modal workspace proxy-tokens update wk-123 name production-webhooks
```

**Usage**:

```shell
modal workspace proxy-tokens update [OPTIONS] TOKEN_ID SETTING VALUE
```

**Options**:

* `--help`: Show this message and exit.

## `modal workspace service-users`

Manage Service Users. Must be workspace manager or owner.

Service users are programmatic accounts that allow automated systems to interact with Modal. They're
ideal for CI/CD pipelines, automated deployments, and other workflows that need to authenticate.

Service User credentials are typically made available to a process as environment variables:

```
export MODAL_TOKEN_ID=your-token-id
export MODAL_TOKEN_SECRET=your-token-secret
```

A newly created Service User has no permissions by default. In order to interact with a specific
Environment, Service Users must be granted explicit permissions.

See https://modal.com/docs/guide/service-users for more information.

**Usage**:

```shell
modal workspace service-users [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `create`: Create a Service User in this workspace.
* `delete`: Delete a Service User in this Workspace.
* `info`: Inspect a Service User in this workspace.
* `list`: List all Service Users in this workspace.
* `rotate`: Rotate the credentials of the specified Service Users.
* `set-role`: Update a Service User's role in a specific Environment.

### `modal workspace service-users create`

Create a Service User in this workspace.

In order to run this command, you must have at least Manager level permissions in the Workspace.

By default, Service Users have no permissions. To explicitly grant the Service User permissions
to interact with a given environment, use [`modal workspace service-users set-role`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-set-role)
or [`modal environment roles update`](https://modal.com/docs/cli/latest/environment#modal-environment-roles-update).

Optionally, you can also specify an expiration window by passing `--expires-in`. After the specified
amount of time elapses, this Service User's credentials will stop working. The option expects a
positive integer value, optionally suffixed by the units `s`, `m`, `h`, or `d`, meaning seconds,
minutes, hours, and days respectively. If no suffix is provided, the value is interpreted as
seconds. If `--expires-in` is not provided, the newly created Service User's credentials will
never expire. Expired credentials may be refreshed using [`modal workspace service-users rotate`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-rotate)

Examples:

```bash
# Create a Service User named `test-1`, which never expires:
modal workspace service-users create test-1

# Two ways of creating a Service User which is valid for an hour:
modal workspace service-users create test-2 --expires-in 3600
modal workspace service-users create test-3 --expires-in 1h

# Create a Service User which is valid for 1 year, outputting JSON:
modal workspace service-users create test-4 --expires-in 365d --json
```

**Usage**:

```shell
modal workspace service-users create [OPTIONS] NAME
```

**Options**:

* `--expires-in TEXT`: Expiration time. Accepts integers (interpreted as seconds), as well as values suffixed by `s`, `m`, `h`, or `d`.
* `--json`: Output as JSON.
* `--help`: Show this message and exit.

### `modal workspace service-users delete`

Delete a Service User in this Workspace.

Note that this action is irreversible. Any existing processes / scripts that use the credentials
associated with the target Service User will stop being able to authenticate with Modal.

```bash
# Delete the Service User named `test-service-user`
modal workspace service-users delete test-service-user
```

**Usage**:

```shell
modal workspace service-users delete [OPTIONS] NAME
```

**Options**:

* `--allow-missing`: Don't error if the Service User doesn't exist.
* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace service-users info`

Inspect a Service User in this workspace.

Examples:

```bash
# Inspect the Service User named `test-service-user`
modal workspace service-users info test-service-user

# Inspect the Service User named `test-service-user-2`, outputting JSON
modal workspace service-users info test-service-user-2 --json
```

**Usage**:

```shell
modal workspace service-users info [OPTIONS] NAME
```

**Options**:

* `--json`: Output as JSON.
* `--help`: Show this message and exit.

### `modal workspace service-users list`

List all Service Users in this workspace.

In order to run this command, you must have at least Manager level permissions in the Workspace.

Examples:

```bash
# List all Service Users with a human-readable output format
modal workspace service-users list

# List all Service Users and return JSON output
modal workspace service-users list --json
```

**Usage**:

```shell
modal workspace service-users list [OPTIONS]
```

**Options**:

* `--json`: Output as JSON.
* `--help`: Show this message and exit.

### `modal workspace service-users rotate`

Rotate the credentials of the specified Service Users.

This operation will create new credentials paired with the Service Users, while also invalidating
any existing credentials. Like in [`modal workspace service-users create`](https://modal.com/docs/cli/latest/workspace#modal-workspace-service-users-create),
you can provide an expiration time for the new credentials using `--expires-in`.

Additionally, you may optionally provide a grace period using `--grace-period`. If specified,
any previous credentials will continue to work for the provided amount of time.

Examples:

```bash
# Rotate the credentials for `test-1`
modal workspace service-users rotate test-1

# Two ways of rotating credentials, where both are configured to expire in 1 hour
modal workspace service-users rotate test-2 --expires-in 3600
modal workspace service-users rotate test-3 --expires-in 1h

# Rotate credentials, while leaving the existing credentials active for 1 hour, outputting JSON:
modal workspace service-users rotate test-4 --grace-period 1h --json
```

**Usage**:

```shell
modal workspace service-users rotate [OPTIONS] [SERVICE_USER_NAMES]...
```

**Options**:

* `--expires-in TEXT`: Amount of time before the newly created credentials expire. Accepts integers (interpreted as seconds), as well as values suffixed by `s`, `m`, `h`, or `d`.
* `--grace-period TEXT`: Grace period before existing credentials are revoked. Accepts integers (interpreted as seconds), as well as values suffixed by `s`, `m`, `h`, or `d`.
* `--allow-missing`: Don't error if any of the specified Service Users don't exist.
* `--json`: Output as JSON.
* `-y, --yes`: Run without pausing for confirmation.
* `--help`: Show this message and exit.

### `modal workspace service-users set-role`

Update a Service User's role in a specific Environment.

Examples:

```bash
# Give Contributor access in Environment `main` to Service User `test-service-user`
modal workspace service-users set-role test-service-user main contributor

# Revoke access to Environment `prod` from Service User `test-service-user`
modal workspace service-users set-role test-service-user prod no-access
```

**Usage**:

```shell
modal workspace service-users set-role [OPTIONS] SERVICE_USER_NAME ENVIRONMENT_NAME ROLE
```

**Options**:

* `--help`: Show this message and exit.

## `modal workspace settings`

Manage workspace settings. Must be workspace manager or owner.

**Usage**:

```shell
modal workspace settings [OPTIONS] COMMAND [ARGS]...
```

**Options**:

* `--help`: Show this message and exit.

**Commands**:

* `list`: View the current settings for the workspace.
* `set`: Update a workspace setting.

### `modal workspace settings list`

View the current settings for the workspace.

**Usage**:

```shell
modal workspace settings list [OPTIONS]
```

**Options**:

* `--json`
* `--help`: Show this message and exit.

### `modal workspace settings set`

Update a workspace setting. Must be workspace manager or owner.

The following settings can be updated:

* `image-builder-version`: The image builder version determines the software included in our base images.
* `default-environment`: The default environment to use when the environment is omitted from SDK or CLI methods.

Usage:

* `modal workspace settings set image-builder-version 2025.06`
* `modal workspace settings set default-environment main`

**Usage**:

```shell
modal workspace settings set [OPTIONS] SETTING VALUE
```

**Options**:

* `--help`: Show this message and exit.
