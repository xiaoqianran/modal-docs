<!-- modal-docs: machine-translated zh-CN from English source -->

# 部署你自己的LLM推理服务器

对于 Modal 上的 LLM 推理，我们建议从
[模型 API](https://modal.com/docs/examples/llm_inference_quickstart)。
您按代币付费，Modal 管理容量。如果您需要专用 GPU，
控制缩放，或者你自己微调权重，尝试
[终点](https://modal.com/docs/examples/llm_endpoint)。
Modal 在这两种情况下都会为您优化推理引擎。

运行你自己的[推理服务器](https://modal.com/docs/guide/servers)
如果您需要[模型库](https://modal.com/library)之外的模型
或者想要自定义引擎的设置。如果您已经有一个端点，
你可以[复制其生成的`serve.py`](https://modal.com/docs/guide/endpoints#view-the-generated-source)
进入您自己的应用程序并从那里开始。我们将在单个 B200 上为 Qwen4 提供 [SGLang](https://docs.sglang.io/)
GPU 使用针对低延迟进行优化的配置。

## 设置

[`uv`](https://docs.astral.sh/uv/) 安装 Modal 和 OpenAI 客户端
在你的机器上。

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["modal==1.7.1", "openai==2.54.0"]
# ///
```

我们固定[Qwen4-35B-A3B FP8 检查点](https://huggingface.co/Qwen/Qwen4-35B-A3B-FP8)
和 SGLang 图像。 A [卷](https://modal.com/docs/guide/volumes)
存储权重、编译内核和 FlashInfer 调整结果
因此新容器可以重复使用它们。

```python
import os
import subprocess
import uuid
from time import monotonic, sleep

import modal

app = modal.App("example-llm-serving")
port = 8000
model = "Qwen/Qwen4-35B-A3B-FP8"
revision = "96ea0a8503cae69ab63ba4710bce595e50d2998e"

cache = modal.Volume.from_name(
    "example-sglang-weights", version=2, create_if_missing=True
)
image = (
    modal.Image.from_registry(
        "lmsysorg/sglang:qwen4@sha256:a574b8c4d271459718a64f9dacd5ba373fcd4e75ee99770abeab4203557eccbd"
    )
    .entrypoint([])
    .env(
        {
            "HF_HOME": "/cache",
            "HF_XET_HIGH_PERFORMANCE": "1",  # Let Xet use all CPU cores for downloads.
            "SGLANG_CACHE_DIR": "/cache/sglang-b200",
            "SGLANG_JIT_CACHE_DIR": "/cache/sglang-b200/jit",
        }
    )
)

```

## 配置 SGLang

我们使用4位KV缓存来减少GPU内存使用并容纳更多
并发请求。我们还启用
[推测解码](https://modal.com/docs/guide/high-performance-llm-inference)
以减少令牌之间的时间。
这些设置特定于 B200 上的 Qwen4。请参阅
【SGLang Cookbook中的Qwen4菜谱】(https://docs.sglang.io/cookbook/autoregressive/Qwen/Qwen4-35B-A3B#hw=b200\&variant=35b-a3b\&quant=fp8\&strategy=mtp)
了解更多选项并根据您自己的工作负载对任何更改进行基准测试。

```python
server_args = [
    f"--model-path={model}",
    f"--revision={revision}",
    "--host=0.0.0.0",
    f"--port={port}",
    "--trust-remote-code",
    "--reasoning-parser=qwen4",
    "--tool-call-parser=qwen4",
    "--chunked-prefill-size=8192",
    "--kv-cache-dtype=fp4_e4m3_block16",
    "--linear-attn-decode-backend=flashinfer",
    "--linear-attn-prefill-backend=flashinfer",
    "--mamba-ssm-dtype=bfloat16",
    "--qsa-indexer-dtype=bfloat16",
    "--no-ple-offload-embedding",
    "--max-running-requests=256",
    "--mem-fraction-static=0.85",
    "--speculative-algorithm=NEXTN",
    "--speculative-eagle-topk=1",
    "--speculative-num-draft-tokens=4",
    "--speculative-num-steps=3",
]

```

## 启动并预热服务器

Modal 等待 `@modal.enter()` 完成，然后再将流量路由到
容器。我们等待 SGLang 的健康检查通过，然后发送一个简短的消息
请求在服务第一个用户请求之前预热模型。

```python
def warm_up(process):
    import requests

    base_url = f"http://127.0.0.1:{port}"
    deadline = monotonic() + 15 * 60
    while monotonic() < deadline:
        if process.poll() is not None:
            raise RuntimeError(f"SGLang exited with code {process.returncode}")
        try:
            if requests.get(f"{base_url}/health", timeout=5).ok:
                break
        except (requests.ConnectionError, requests.Timeout):
            pass
        sleep(2)
    else:
        raise TimeoutError("SGLang did not become healthy")

    requests.post(
        f"{base_url}/v1/chat/completions",
        json={
            "model": model,
            "messages": [{"role": "user", "content": "Hello!"}],
            "reasoning_effort": "none",
            "max_tokens": 16,
        },
        timeout=30,
    ).raise_for_status()


@app.server(
    image=image,
    gpu="B200",
    cpu=8,
    memory=192 * 1024,
    volumes={"/cache": cache},
    port=port,
    target_concurrency=48,
    startup_timeout=20 * 60,
    exit_grace_period=30,
)
class ModelServer:
    @modal.enter()
    def start(self):
        self.process = subprocess.Popen(["sglang", "serve", *server_args])
        warm_up(self.process)

    @modal.exit()
    def stop(self):
        self.process.terminate()


```

## 流式传输对话

我们将使用 OpenAI 客户端传输两个回复。服务器需要一个
默认为[代理令牌](https://modal.com/docs/guide/webhook-proxy-auth)。
使用可访问您的环境的令牌或在下面创建一个令牌。
在运行客户端的 shell 中导出其 ID 和密码。

```bash
modal workspace proxy-tokens create --name example-llm-server
export MODAL_PROXY_TOKEN_ID=wk-... MODAL_PROXY_TOKEN_SECRET=ws-...
```

如果您的工作区使用 [RBAC](https://modal.com/docs/guide/rbac#proxy-tokens)，
授予对您的环境的令牌访问权限
`modal workspace proxy-tokens allow "$MODAL_PROXY_TOKEN_ID" <environment-name>`。

如果没有容器准备就绪，代理将返回 HTTP 503。重试聊天
请求直到流打开。我们测量第一个文本的时间
成功尝试的开始。

```python
def start_stream(client, messages, headers):
    import openai

    deadline = monotonic() + 20 * 60
    while monotonic() < deadline:
        start = monotonic()
        try:
            stream = client.chat.completions.create(
                model=model,
                messages=messages,
                extra_headers=headers,
                reasoning_effort="none",
                temperature=0,
                max_tokens=256,
                stream=True,
            )
            return start, stream
        except openai.APIStatusError as exc:
            if exc.status_code != 503:
                raise
            sleep(2)
    raise TimeoutError("No server container became ready")


```

我们每回合都会发送完整的对话历史记录。使用一个
[关联键](https://modal.com/docs/guide/servers#request-routing)
每个对话有助于 Modal 将每个回合路由到同一个容器，
其中 SGLang 可以重用任何缓存的前缀。

```python
def stream_chat():
    from openai import OpenAI

    url = ModelServer.get_url()
    key = (
        f"{os.environ['MODAL_PROXY_TOKEN_ID']}.{os.environ['MODAL_PROXY_TOKEN_SECRET']}"
    )
    with OpenAI(base_url=f"{url}/v1", api_key=key, max_retries=0) as client:
        print(f"Waiting for {model} at {url} ...", flush=True)
        headers = {"Modal-Routing-Affinity-Key": str(uuid.uuid4())}
        messages = []
        for prompt in [
            "In two sentences, explain why ocean tides change.",
            "Why are they stronger during a full moon?",
        ]:
            print(f"\n{prompt}")
            messages.append({"role": "user", "content": prompt})
            start, stream = start_stream(client, messages, headers)
            first = None
            reply = ""
            for chunk in stream:
                if chunk.choices and (text := chunk.choices[0].delta.content):
                    if first is None:
                        first = monotonic()
                    reply += text
                    print(text, end="", flush=True)
            if first is None:
                raise RuntimeError("No text received")
            print(f"\nFirst text in {1000 * (first - start):.0f} ms")
            messages.append({"role": "assistant", "content": reply})


```

## 尝试一下
该脚本启动一个临时服务器，传输两个回复，然后停止该服务器。
第一次运行可能需要几分钟时间，同时 SGLang 下载权重，
编译内核并预热。

```python
def main():
    if not os.getenv("MODAL_PROXY_TOKEN_ID") or not os.getenv(
        "MODAL_PROXY_TOKEN_SECRET"
    ):
        raise SystemExit(
            "Export MODAL_PROXY_TOKEN_ID and MODAL_PROXY_TOKEN_SECRET first."
        )
    with app.run():
        stream_chat()


```

```bash
uv run --script llm_inference.py
```

## 部署

运行`modal deploy llm_inference.py`以保持服务器可用。
将 `/v1` 附加到打印的 URL 以获取 OpenAI 客户端的 `base_url`。
完成后，运行 `modal app stop example-llm-serving`。
缓存卷在关闭后仍然存在。如果你不再需要它，
运行`modal volume delete example-sglang-weights`释放存储空间。

## 附录

我们包含以下代码用于测试目的。
它在模态[函数](https://modal.com/docs/guide/functions)中运行客户端，
它从 [Modal Secret](https://modal.com/docs/guide/secrets) 获取代理令牌。

```python
test_app = modal.App("example-llm-serving-test").include(app)
proxy_token_secret = modal.Secret.from_name(
    "example-proxy-token",
    required_keys=["MODAL_PROXY_TOKEN_ID", "MODAL_PROXY_TOKEN_SECRET"],
)


@test_app.function(
    image=modal.Image.debian_slim(python_version="3.12").uv_pip_install(
        "openai==2.54.0"
    ),
    secrets=[proxy_token_secret],
    timeout=25 * 60,
)
def remote_demo():
    stream_chat()


@test_app.local_entrypoint()
def test():
    remote_demo.remote()


if __name__ == "__main__":
    main()

```