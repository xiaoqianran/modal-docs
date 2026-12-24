<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用 Endpoints 运行 LLM 推理

与按代币收费的 [Model API](https://modal.com/docs/guide/model-apis) 不同，Modal
[Endpoint](https://modal.com/docs/guide/endpoints) 向您收取专用费用
GPU 容量和其他资源[当其容器运行时](https://modal.com/docs/guide/endpoints#pricing)。
每个容器在一个或多个 GPU 上运行推理服务器的副本。
即使在两次请求之间，您也按秒付费。
Modal 为您的开放权重模型设置推理服务器并给出
您是一个与 OpenAI 兼容的 URL。
您可以控制端点的扩展方式。如果它缩放到零
容器、计算费用停止。下一个请求触发*冷启动*
并等待新容器将模型加载到 GPU 上。

在底层，每个端点都由 [Modal App](https://modal.com/docs/guide/apps) 支持。
在仪表板中，您可以
[查看Python源代码](https://modal.com/docs/guide/endpoints#view-the-generated-source)
模态生成为您的模型提供服务。如果你想完全控制
推理服务器，您可以复制该代码、自定义它并部署它
作为一个单独的模态应用程序。

如果您不熟悉 LLM 推理，我们建议您从模型 API 开始
并根据您的工作量对其进行基准测试。如果你经常打模特的
[并发限制](https://modal.com/docs/guide/model-apis#model-limits)
或者在峰值负载时需要更可预测的响应时间，请尝试相同的工作负载
在端点上。您获得专用 GPU 容量并可以控制它的使用方式
随着流量的增长而扩展。端点还可以让您
[提供自定义权重](https://modal.com/docs/guide/endpoints#serve-custom-weights)
来自拥抱面或模态体积。

在此示例中，我们将部署 [Qwen4-35B-A3B](https://modal.com/library/qwen/qwen4-35b-a3b)
在端点上测量一个容器可以处理多少个请求
在请求开始排队之前立即执行。

## 设置

要通过端点使用模型，您需要使用
[代理令牌](https://modal.com/docs/guide/webhook-proxy-auth)。
创建代理令牌并将其 ID 和密钥导出为环境变量。

```bash
modal workspace proxy-tokens create --name example-llm-endpoint-token
export MODAL_PROXY_TOKEN_ID=wk-... MODAL_PROXY_TOKEN_SECRET=ws-...
```

如果您的工作区使用 [RBAC](https://modal.com/docs/guide/rbac#proxy-tokens)，授予对您的环境的令牌访问权限
`modal workspace proxy-tokens allow "$MODAL_PROXY_TOKEN_ID" <environment-name>`。

此示例是在您的计算机上运行的脚本。
[`uv`](https://docs.astral.sh/uv/) 从下面的元数据安装其依赖项。

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["modal==1.7.0", "openai==2.54.0"]
# ///
```

```python
import asyncio
import json
import os
import subprocess
import sys
from itertools import cycle
from math import ceil
from time import perf_counter, sleep

import modal

MINUTES = 60  # seconds

```

## 部署您的端点

如果您的端点中尚不存在该端点，则该脚本会创建该端点
当前环境。
我们设置了`--max-containers 1`，所以所有请求都会发送到同一个容器。

```python
MODEL = "Qwen/Qwen4-35B-A3B"
ENDPOINT_NAME = "example-qwen4-35b-a3b-endpoint"
ENDPOINT_CLI = [sys.executable, "-m", "modal", "endpoint"]


def create_endpoint_if_missing():
    endpoints = json.loads(subprocess.check_output([*ENDPOINT_CLI, "list", "--json"]))
    if any(endpoint["name"] == ENDPOINT_NAME for endpoint in endpoints):
        return
    subprocess.run(
        [
            *ENDPOINT_CLI,
            "create",
            f"--name={ENDPOINT_NAME}",
            f"--model={MODEL}",
            "--min-containers=0",
            "--max-containers=1",
            "--scaledown-window=60",
        ],
        check=True,
    )


```

运行该示例时，在
[仪表板](https://modal.com/endpoints) 并选择**来源**。
`serve.py`的第一行显示了哪些GPU和推理引擎
端点使用。向下滚动至[`@app.server()`](https://modal.com/docs/guide/servers)
从我们的 CLI 命令查看缩放设置。
至少有零个容器和 60 秒的缩小窗口，
端点可以在没有请求的情况下在一分钟后缩放到零。
Modal 会缓存权重，但冷启动仍可能需要几分钟的时间。
服务器准备就绪后，我们将启动时钟。

## 等待端点

我们使用`modal endpoint info`等待部署上线
并获取 URL 和型号名称
[OpenAI 客户端](https://modal.com/docs/examples/llm_inference_quickstart#connect-with-the-openai-client)。
如果该名称已被使用，我们会在发送任何流量之前检查模型。

```python
def wait_for_endpoint():
    print(f"Waiting for {ENDPOINT_NAME} to go live...")
    deadline = perf_counter() + 20 * MINUTES
    while perf_counter() < deadline:
        info = json.loads(
            subprocess.check_output([*ENDPOINT_CLI, "info", ENDPOINT_NAME, "--json"])
        )
        if info["serving_mode"] != "dedicated" or info["repo_id"] not in (
            MODEL,
            f"{MODEL}-FP8",
        ):
            raise RuntimeError(
                f"{ENDPOINT_NAME} is not an Endpoint serving {MODEL}. "
                "Choose another ENDPOINT_NAME."
            )
        if info["status"] == "live" and info["service_url"]:
            return info["service_url"], info["model_name"]
        if info["status"] not in ("provisioning", "live"):
            raise RuntimeError(f"Endpoint {ENDPOINT_NAME} is {info['status']}.")
        sleep(10)
    raise TimeoutError(f"Endpoint {ENDPOINT_NAME} did not go live.")


```

## 设置基准

我们要求模型向不同的受众解释科学主题，从
水手的潮汐和徒步旅行者的闪电。我们关闭推理
(`reasoning_effort="none"`)，将温度设置为零，并限制
每个回复的长度。

我们测试了 7 个并发级别，从 8 到 256 个请求。
为了保证八个请求顺利进行，我们启动了八个工作人员。每个发送一个
收到回复后立即发出新提示。

30秒后，我们停止发送请求并等待剩余的时间
回复。我们通过除以输出总数来计算吞吐量
按经过的时间计算令牌，包括等待最后回复的时间。

```python
PROMPTS = [
    f"Write a 300-word explanation of {topic} for {reader}."
    for topic in ["tides", "auroras", "fog", "lightning", "snow", "rainbows"]
    for reader in ["hikers", "pilots", "sailors", "gardeners"]
]


async def benchmark(client, model, concurrency):
    prompts = cycle(PROMPTS)
    latencies = []
    start = perf_counter()

    async def worker():
        tokens = 0
        while perf_counter() - start < 30:
            sent = perf_counter()
            reply = await client.chat.completions.create(
                model=model,
                messages=[{"role": "user", "content": next(prompts)}],
                temperature=0,
                reasoning_effort="none",
                max_tokens=512,
            )
            latencies.append(perf_counter() - sent)
            tokens += reply.usage.completion_tokens
        return tokens

    counts = await asyncio.gather(*(worker() for _ in range(concurrency)))
    throughput = sum(counts) / (perf_counter() - start)
    p95 = sorted(latencies)[ceil(0.95 * len(latencies)) - 1]
    print(f"{concurrency:3} in flight   {throughput:,.0f} tokens/s   p95 {p95:.2f}s")


```

## 运行基准测试
我们将 `/v1` 附加到端点 URL 并使用代理令牌 ID 和
Secret，添加一个句点，作为 OpenAI 客户端的 API 密钥。

活动端点可以有零个正在运行的容器。在冷启动期间，
客户端通过退避重试`/v1/models`。服务器准备就绪后，
我们对每个并发级别进行一次计时，并关闭重试。

```python
async def demo(url, model):
    import openai

    token_id = os.environ["MODAL_PROXY_TOKEN_ID"]
    secret = os.environ["MODAL_PROXY_TOKEN_SECRET"]
    async with openai.AsyncOpenAI(
        base_url=f"{url}/v1",
        api_key=f"{token_id}.{secret}",
        max_retries=0,
    ) as client:
        print("Waiting for the Endpoint to be ready...")
        async with asyncio.timeout(20 * MINUTES):
            await client.with_options(max_retries=180).models.list()

        for concurrency in [8, 48, 96, 128, 157, 192, 256]:
            await benchmark(client, model, concurrency)


def main():
    if not os.getenv("MODAL_PROXY_TOKEN_ID") or not os.getenv(
        "MODAL_PROXY_TOKEN_SECRET"
    ):
        raise SystemExit(
            "Export MODAL_PROXY_TOKEN_ID and MODAL_PROXY_TOKEN_SECRET first."
        )
    create_endpoint_if_missing()
    url, model = wait_for_endpoint()
    asyncio.run(demo(url, model))


```

运行示例。

```bash
uv run --script llm_endpoint.py
```

该脚本打印每个并发级别的吞吐量和 p95 延迟。

## 一个集装箱可以处理多少流量？

对于如下所示的运行，Modal 的默认配置使用 SGLang 来
在单个 NVIDIA B200 GPU 上为具有 FP8 权重的 Qwen4-35B-A3B 提供服务。
要检查端点的配置，请打开 **Source** 下的 `serve.py`
在[仪表板](https://modal.com/endpoints)。

顶部图表显示每秒输出令牌的吞吐量。
下图显示了 p95 端到端 (E2E) 延迟。

![随着并发请求的增加，吞吐量会上升，然后在虚线附近变平。超过该点，p95 延迟会急剧上升。](https://modal-cdn.com/marketing/images/qwen4-throughput-30s.webp)

首先，当我们发送时，容器每秒生成更多令牌
更多并行请求。过了虚线，吞吐量趋于平稳
而p95延迟不断上升。为此，容器已饱和
工作负载，因此额外的请求在队列中等待。

## 扩展到更多容器

我们设置`--max-containers 1`来衡量一个集装箱有多少流量
可以处理。如果您需要更多吞吐量，请提高**最大容器**
端点仪表板中的**概述 → 自动缩放**。那么莫代尔就可以
随着流量的增长添加容器。您为每个额外的容器付费
当它运行时。

## 清理

完成后，停止端点以删除部署及其模型缓存。

```bash
modal endpoint stop example-qwen4-35b-a3b-endpoint
```

## 附录

我们包含以下代码用于测试目的。
它在模态 [函数](https://modal.com/docs/guide/functions) 中运行示例，
它从 [Modal Secret](https://modal.com/docs/guide/secrets) 获取代理令牌。

```python
app = modal.App("example-llm-endpoint")
image = modal.Image.debian_slim(python_version="3.12").uv_pip_install("openai==2.54.0")
proxy_token_secret = modal.Secret.from_name(
    "example-proxy-token",
    required_keys=["MODAL_PROXY_TOKEN_ID", "MODAL_PROXY_TOKEN_SECRET"],
)


@app.function(image=image, secrets=[proxy_token_secret], timeout=20 * MINUTES)
async def remote_demo(url, model):
    await demo(url, model)


@app.local_entrypoint()
def test():
    create_endpoint_if_missing()
    url, model = wait_for_endpoint()
    remote_demo.remote(url, model)


if __name__ == "__main__":
    main()

```