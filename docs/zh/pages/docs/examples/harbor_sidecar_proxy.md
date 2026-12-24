<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用代理 Sidecar 将 Secrets 注入到 Harbor 代理中

[Harbor](https://docs.harborframework.com)是一个评估和
在沙盒环境中优化代理和语言模型，例如 [Modal
沙箱](https://modal.com/docs/guide/sandboxes)。在Harbor中，代理直接运行
在沙盒内部，这意味着它的整个环境，包括秘密，都是可见的
代理执行的任何代码。因此，代理运行的任何命令都可以读取或泄漏
那些凭证。

[Sidecar](https://modal.com/docs/guide/sandbox-sidecars) 通过运行
与主沙箱位于同一主机上的隔离容器，通过低延迟连接
本地桥接网络。因为Sandbox无法访问Sidecar的文件系统或
环境中，它只能与 Sidecar 公开的特定端点进行通信。这让
您将秘密存储在 Sidecar 和代理请求中，而无需公开
代理执行环境的凭据。

在此示例中，我们将使用 Harbor 的默认代理 Sidecar 将机密注入到
上游 LLM API 调用。然后，我们换入自定义代理以展示如何运行
Sidecar 中的任意请求级逻辑，例如跨不同的路由调用
模型 API、编辑有效负载，或者像我们在这里所做的那样，检查要阻止的请求
具体的工具调用。

## 设置

该脚本需要在本地安装一些依赖项。我们包括
遵循[内联脚本元数据](https://peps.python.org/pep-0723/)，以便
像[`uv`](https://docs.astral.sh/uv/)这样的工具可以自动安装这些
依赖关系。

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#   "harbor[modal]==0.28.0",
#   "modal~=1.6.3",
# ]
# ///
```

要运行此示例：

```shell
uv run --python 3.12 --script 03_sandboxes/harbor_sidecar_proxy.py
```

```python
import argparse
import json
import subprocess
import sys
import tempfile
import time
from pathlib import Path
from urllib.parse import urlparse

```

## 选择上游

您可以将机密注入到对您使用的任何上游 LLM API 的调用中。在这里我们将
创建一个[Model API](https://modal.com/docs/guide/model-apis)来获取
OpenAI 兼容的 LLM 端点默认受 [代理
代币](https://modal.com/docs/guide/webhook-proxy-auth)。我们将其凭证存储在
[Modal Secret](https://modal.com/docs/guide/secrets) 仅安装在Sidecar，因此沙箱中运行的不受信任的代码永远看不到它们：

```shell
modal workspace proxy-tokens create --name example-harbor-token
modal workspace proxy-tokens allow <token-id> main
modal secret create example-proxy-token \
  MODAL_PROXY_TOKEN_ID=<token-id> MODAL_PROXY_TOKEN_SECRET=<token-secret>
```

```python
ENDPOINT_NAME = "example-harbor-sidecar"
MODEL = "moonshotai/Kimi-K3.1-Pro"
SECRET_NAME = "example-proxy-token"
SIDECAR_NAME = "egress-proxy"

ENDPOINT_CLI = [sys.executable, "-m", "modal", "endpoint"]


def create_endpoint_if_missing() -> None:
    endpoints = json.loads(
        subprocess.check_output([*ENDPOINT_CLI, "list", "--json"], text=True)
    )
    if any(endpoint["name"] == ENDPOINT_NAME for endpoint in endpoints):
        return
    subprocess.run(
        [
            *ENDPOINT_CLI,
            "create",
            "--shared",
            "--name",
            ENDPOINT_NAME,
            "--model",
            MODEL,
        ],
        check=True,
    )


def wait_for_endpoint_host() -> str:
    deadline = time.monotonic() + 600
    while True:
        info = json.loads(
            subprocess.check_output(
                [*ENDPOINT_CLI, "info", ENDPOINT_NAME, "--json"], text=True
            )
        )
        if info["status"] == "live" and info["service_url"]:
            return urlparse(info["service_url"]).hostname
        if time.monotonic() >= deadline:
            raise TimeoutError(f"Timed out waiting for Model API {ENDPOINT_NAME!r}.")
        time.sleep(5)


```

## 定义任务

一个Harbor [任务](https://docs.harborframework.com/tasks/overview)是一个目录
用于设置环境、指示代理并验证结果的文件。每个
该任务的尝试是一次试验，它在自己的环境中运行（沙箱及其
边车）。我们的任务要求代理创建一个文件； `tests/test.sh` 检查并
将`1`或`0`写入Harbor的通过/失败文件`reward.txt`。我们阻止沙箱的
出站网络为`network_mode = "no-network"`，因此Sidecar是代理的
拨打 LLM 电话的唯一方法。

```python
TASK_FILES = {
    "task.toml": """schema_version = "1.4"
[environment]
network_mode = "no-network"
workdir = "/app"
[agent]
timeout_sec = 600
""",
    "environment/Dockerfile": """FROM python:3.12-slim
RUN pip install uv
RUN uv python install 3.12 \\
    && uv tool install --python 3.12 mini-swe-agent==2.4.6 \\
        --with 'litellm[mcp]==1.112.3' --with orjson==3.13.0 --with fastapi==0.165.2
WORKDIR /app
""",
    "instruction.md": (
        "Create the file `hello.txt` in `/app` containing exactly: "
        "hello from a Sidecar\n"
    ),
    "tests/test.sh": """#!/bin/bash
if [ "$(cat /app/hello.txt 2>/dev/null)" = "hello from a Sidecar" ]; then
  echo 1 > /logs/verifier/reward.txt
else
  echo 0 > /logs/verifier/reward.txt
  exit 1
fi
""",
}

```

## 使用默认代理
省略 `command`、`image` 和 `files` 运行 Harbor 的 [默认
代理](https://docs.harborframework.com/tasks/network-policies#modal-sidecars)，其中
将请求转发到上游并填充来自上游的`{VAR}`标头占位符
Sidecar 的安装秘密。

```python
def default_sidecar(upstream_host: str) -> dict:
    return {
        "name": SIDECAR_NAME,
        "secrets": [SECRET_NAME],
        "allowed_hosts": [upstream_host],
        "env": {
            "HARBOR_PROXY_UPSTREAM": upstream_host,
            "HARBOR_PROXY_HEADERS": json.dumps(
                {
                    "Modal-Key": "{MODAL_PROXY_TOKEN_ID}",
                    "Modal-Secret": "{MODAL_PROXY_TOKEN_SECRET}",
                }
            ),
        },
    }


```

## 使用自定义代理阻止`web_search`

如果您的上游主机名还提供像 `web_search` 和您的代理这样的工具怎么办
用它们来奖励黑客？这些请求与代理的 LLM 调用发送到同一主机，
因此默认代理会像任何其他请求一样转发它们。为了阻止它们，我们可以运行
Sidecar 中的 [mitmproxy](https://mitmproxy.org/)，带有阻止任何
包含非`function`工具的请求。

```python
FILTER_ADDON = """\
import os

from mitmproxy import http


def request(flow: http.HTTPFlow) -> None:
    body = flow.request.json() if flow.request.content else {}
    tools = body.get("tools") or []
    if "web_search_options" in body or any(t.get("type") != "function" for t in tools):
        flow.response = http.Response.make(403, b"only function tools are allowed")
        return
    flow.request.headers.pop("authorization", None)
    flow.request.headers["Modal-Key"] = os.environ["MODAL_PROXY_TOKEN_ID"]
    flow.request.headers["Modal-Secret"] = os.environ["MODAL_PROXY_TOKEN_SECRET"]
"""


def custom_sidecar(addon_file: Path, upstream_host: str) -> dict:
    return {
        "name": SIDECAR_NAME,
        "image": "mitmproxy/mitmproxy:12.3.1",
        "command": [
            "mitmdump",
            "--mode",
            f"reverse:https://{upstream_host}@8080",
            "--scripts",
            "/opt/filter_addon.py",
        ],
        "files": {"/opt/filter_addon.py": str(addon_file)},
        "secrets": [SECRET_NAME],
        "allowed_hosts": [upstream_host],
        "ready_port": 8080,
    }


```

## 运行评估

举个例子，我们运行
[`mini-swe-agent`](https://github.com/SWE-agent/mini-swe-agent) 并点
[`--base-url`](https://docs.harborframework.com/agents/base-url-management) 在
Sidecar，因此所有 LLM 流量都通过它。因为代理仍然需要 API
key 开始，我们传递一个虚拟值，而 Sidecar 处理真正的身份验证。

```python
def run_trials(label: str, sidecar: dict, n_parallel: int) -> bool:
    jobs = Path(tempfile.mkdtemp(prefix=f"harbor-{label}-"))
    with tempfile.TemporaryDirectory() as tmp:
        task = Path(tmp) / "task"
        for name, contents in TASK_FILES.items():
            path = task / name
            path.parent.mkdir(parents=True, exist_ok=True)
            path.write_text(contents)
            if name.endswith(".sh"):
                path.chmod(0o755)
        subprocess.run(
            [
                "harbor",
                "run",
                "--path",
                str(task),
                "--agent",
                "mini-swe-agent",
                "--model",
                f"openai/{MODEL}",
                "--base-url",
                f"http://{SIDECAR_NAME}:8080/v1",
                "--ae",
                "MSWEA_API_KEY=dummy",
                "--ak",
                "skip_install=true",
                "--env",
                "modal",
                "--ek",
                f"sidecars={json.dumps([sidecar])}",
                "--n-samples",
                str(n_parallel),
                "--n-concurrent",
                str(n_parallel),
                "--jobs-dir",
                str(jobs),
                "--yes",
                "--quiet",
            ],
            check=True,
        )
        rewards = [p.read_text().strip() for p in jobs.glob("**/reward.txt")]
    passed = sum(r == "1" for r in rewards)
    print(f"{label} proxy: {passed}/{n_parallel} trials passed (logs: {jobs})")
    return passed == n_parallel


def main() -> None:
    parser = argparse.ArgumentParser(
        description="Run Harbor evals with secrets injected by a Sidecar proxy."
    )
    parser.add_argument("--n-parallel", type=int, default=8)
    args = parser.parse_args()

    create_endpoint_if_missing()
    upstream_host = wait_for_endpoint_host()

    default_ok = run_trials("default", default_sidecar(upstream_host), args.n_parallel)

    with tempfile.TemporaryDirectory() as tmp:
        addon_file = Path(tmp) / "filter_addon.py"
        addon_file.write_text(FILTER_ADDON)
        custom_ok = run_trials(
            "custom", custom_sidecar(addon_file, upstream_host), args.n_parallel
        )

    if not (default_ok and custom_ok):
        raise SystemExit(1)


if __name__ == "__main__":
    main()

```