<!-- modal-docs: machine-translated zh-CN from English source -->

# 在模态沙箱中运行 Claude 代码

此示例演示如何在模态中运行 Claude 代码
[沙盒](https://modal.com/docs/guide/sandbox) 用于分析 GitHub 存储库。
沙盒提供了一个隔离的环境，代理可以在其中安全地执行代码
并检查文件。

```python
import modal
from modal.container_process import ContainerProcess

app = modal.App.lookup("example-sandbox-agent", create_if_missing=True)

```

首先，我们创建一个包含 Claude Code 的自定义 [Image](https://modal.com/docs/guide/images)
并安装了 git。

```python
image = (
    modal.Image.debian_slim(python_version="3.12")
    .apt_install("curl", "git")
    .env({"PATH": "/root/.local/bin:$PATH"})  # add claude to path
    .run_commands(
        "curl -fsSL https://claude.ai/install.sh | bash",
    )
)

```

然后我们创建沙盒。

```python
with modal.enable_output():
    sandbox = modal.Sandbox.create(app=app, image=image)
print(f"Sandbox ID: {sandbox.object_id}")

```

接下来，我们将克隆 Claude Code 将处理的存储库。
我们将使用 [Modal 示例存储库](https://github.com/modal-labs/modal-examples)
这个例子是其中的一部分。

我们通过[`exec`](https://modal.com/docs/reference/modal.Sandbox#exec)uting触发克隆`git` 作为沙盒内的进程。然后我们`.wait`让它完成。
您可以阅读有关管理界面的更多信息
沙盒中的`ContainerProcess`[此处](https://modal.com/docs/reference/modal.container_process)。

```python
repo_url = "https://github.com/modal-labs/modal-examples"
git_ps: ContainerProcess = sandbox.exec(
    "git", "clone", "--depth", "1", repo_url, "/repo"
)
git_ps.wait()
print(f"Cloned '{repo_url}' into /repo.")

```

最后我们将再次使用 `exec` 运行 Claude Code 来分析存储库。
在这里，我们传递 `pty` 标志来给进程一个
[伪终端](https://unix.stackexchange.com/questions/21147/what-are-pseudo-terminals-pty-tty)。

```python
claude_cmd = ["claude", "-p", "What is in this repository?"]

print("\nRunning command:", *claude_cmd)

claude_ps = sandbox.exec(
    *claude_cmd,
    pty=True,  # Adding a PTY is important, since Claude requires it
    secrets=[
        modal.Secret.from_name("anthropic-secret", required_keys=["ANTHROPIC_API_KEY"])
    ],
    workdir="/repo",
)
claude_ps.wait()

```

命令完成后，我们读取`stdout`和`stderr`。

```python
print("\nAgent stdout:\n")
print(claude_ps.stdout.read())

stderr = claude_ps.stderr.read()
if stderr != "":
    print("Agent stderr:", stderr)

```

太好了，您已经在模态沙箱中运行了 Claude 代码！接下来怎么办？

* 想要在存储库设置/构建后快速恢复？尝试[文件系统快照](https://modal.com/docs/guide/sandbox-snapshots#filesystem-snapshots)。
* 更复杂的提示路由和元数据？您可能需要一个[Dict](https://modal.com/docs/guide/dicts)或一个[Queue](https://modal.com/docs/guide/queues)。
* 需要高性能、耐用的存储？尝试[模态体积](https://modal.com/docs/guide/volumes)。
* 将其连接到您的自定义 [MCP 服务器](https://modal.com/docs/examples/mcp_server_stateless)，以便将更多外部上下文传递给您的代理。