<!-- modal-docs: machine-translated zh-CN from English source -->

# LLM 推理入门

想要在 Modal 上使用开放权重模型运行 LLM 推理吗？
这是开始的地方。

最快、最简单的开始方法是
[模型 API](https://modal.com/docs/guide/model-apis)。
Modal 在经过调整的推理引擎上运行模型
并负责 GPU、服务和扩展。
您从我们的[模型库](https://modal.com/library)中选择一个模型，
使用一个命令为其创建一个 API，然后从您的代码中调用它。
您[只需为您使用的代币付费](https://modal.com/docs/guide/model-api-pricing)。
默认情况下，模型 API 也具有[零数据保留](https://modal.com/zdr)。模型 API 与 OpenAI 兼容，因此它们可以轻松交换到您现有的代码中。
在此示例中，我们使用 [`openai` Python 库](https://github.com/openai/openai-python)。
如果您想使用模型 API 作为编码代理的模型，
请参阅[代理集成](https://modal.com/docs/guide/endpoint-integrations)。

## 设置

要通过模型 API 使用模型，您需要使用
[代理令牌](https://modal.com/docs/guide/webhook-proxy-auth)。
创建代理令牌并将其 ID 和密钥导出为环境变量。

```bash
modal workspace proxy-tokens create --name example-inference-token
export MODAL_PROXY_TOKEN_ID=wk-... MODAL_PROXY_TOKEN_SECRET=ws-...
```

如果您的工作区使用[RBAC](https://modal.com/docs/guide/rbac#proxy-tokens)，
授予对您的环境的令牌访问权限
`modal workspace proxy-tokens allow "$MODAL_PROXY_TOKEN_ID" <environment-name>`。

此示例是在您的计算机上运行的脚本。
[`uv`](https://docs.astral.sh/uv/) 从下面的元数据安装其依赖项。

```python
# /// script
# requires-python = ">=3.12"
# dependencies = [
#   "modal~=1.6.4",
#   "openai==2.54.0",
# ]
# ///
```

```python
import json
import os
import subprocess
import sys
import time
import uuid

import modal

MINUTES = 60  # seconds

```

## 创建模型 API
从[模型 API 仪表板](https://modal.com/model-apis) 创建模型 API，
或者从 CLI 使用 `--shared` 和模型 ID。
在此示例中，我们使用 [GLM 5.4](https://modal.com/library/zai/glm-5-4)：

```bash
modal endpoint create --shared --name example-glm-5-4 --model zai-org/GLM-5.4
```

查看所有型号及其价格
[定价页面](https://modal.com/docs/guide/model-api-pricing)。

```python
MODEL = "zai-org/GLM-5.4"
MODEL_API_NAME = "example-glm-5-4"

```

模型 API 存在于环境中，直到您停止它，
因此，此示例的第一次运行会创建它，稍后运行会重用它。
将其保留在原处无需任何成本。您只需在调用时付费。

```python
def create_model_api_if_missing():
    command = [sys.executable, "-m", "modal", "endpoint"]
    endpoints = json.loads(
        subprocess.check_output([*command, "list", "--json"], text=True)
    )
    if any(endpoint["name"] == MODEL_API_NAME for endpoint in endpoints):
        return
    subprocess.run(
        [*command, "create", "--shared", "--name", MODEL_API_NAME, "--model", MODEL],
        check=True,
    )


```

## 连接OpenAI客户端

您可以在仪表板中或使用 `modal endpoint info` 找到模型 API 的 URL。在此示例中，我们通过模型 API 的名称在代码中查找它。

为了调用模型 API，我们创建一个具有两个设置的 OpenAI 客户端。
基本 URL 是模型 API 的 URL，后跟 `/v1`。
API 密钥是代理令牌 ID 和密钥，并加上句点。

新的模型 API 需要一些时间才能开始响应，因此我们要等到它列出其模型。

```python
def connect():
    import openai

    server = modal.Server.from_name(f"ep-{MODEL_API_NAME}", "Server")
    api_key = (
        f"{os.environ['MODAL_PROXY_TOKEN_ID']}.{os.environ['MODAL_PROXY_TOKEN_SECRET']}"
    )
    deadline = time.monotonic() + 5 * MINUTES
    while time.monotonic() < deadline:
        try:
            if url := server.get_url():
                client = openai.OpenAI(base_url=f"{url}/v1", api_key=api_key)
                client.models.list()
                return client
        except openai.AuthenticationError:  # waiting will not fix a rejected token
            raise
        except (modal.exception.NotFoundError, openai.APIError):
            pass
        time.sleep(2)
    raise TimeoutError(f"Model API {MODEL_API_NAME!r} is not ready.")


```

## 文本输入、文本输出

[聊天完成 API](https://platform.openai.com/docs/api-reference/chat)
获取消息列表并返回模型的回复。
`usage` 字段计算您需要支付的代币数量。

```python
def chat(client, model: str):
    completion = client.chat.completions.create(
        model=model,
        messages=[
            {"role": "system", "content": "You answer in one short sentence."},
            {"role": "user", "content": "Why do people use open-weight models?"},
        ],
    )
    message = completion.choices[0].message
    print("Reasoning:", message.reasoning_content)
    print("Answer:", message.content)
    usage = completion.usage
    print(f"Tokens: {usage.prompt_tokens} in, {usage.completion_tokens} out")


```

GLM 5.4 在给出答案之前先给出原因。
使用开放权重模型，您可以获得模型的完整推理，而不是摘要。
它在`reasoning_content`中返回，与`content`中的答案分开，
并算作输出令牌。

```
Reasoning: The user asks why people use open-weight models. I need to answer in one
short sentence.
Answer: People use open-weight models because they can be freely downloaded,
modified, self-hosted, and fine-tuned for privacy, cost savings, and customization
without relying on a proprietary API.
Tokens: 28 in, 58 out
```

## 流式传输回复

传递`stream=True`以获取生成的令牌。
推理首先在 `reasoning_content` 中进行，然后是`content` 中的答案。

```python
def stream(client, model: str):
    chunks = client.chat.completions.create(
        model=model,
        messages=[{"role": "user", "content": "Write a haiku about GPUs."}],
        stream=True,
    )
    for chunk in chunks:
        if not chunk.choices:
            continue
        delta = chunk.choices[0].delta
        if text := getattr(delta, "reasoning_content", None) or delta.content:
            print(text, end="", flush=True)
    print()


```

为了保持简短，我们从下面的输出中删除了大部分推理。

```
The user wants a haiku about GPUs (Graphics Processing Units). A haiku is a
traditional Japanese poem with a 5-7-5 syllable structure.

Let me think about GPUs: they're parallel processors, they render graphics, they
power AI/machine learning, they have thousands of cores, ...

Check: "Thousands of cores hum" = Thou(1)-sands(2) of(3) cores(4) hum(5) = 5 ✓
...

Thousands of cores hum—
rendering worlds in silence,
silicon that dreams.
```

## 使用响应 API

模型 API 还支持
[响应 API](https://platform.openai.com/docs/api-reference/responses)。
响应是输出项的列表，这里是一个 `reasoning` 项和一个 `message` 项，
和 `output_text` 连接消息文本。

```python
def respond(client, model: str):
    response = client.responses.create(
        model=model,
        instructions="You answer in one short sentence.",
        input="What is the difference between a GPU and a CPU?",
    )
    print("Output items:", [item.type for item in response.output])
    print("Answer:", response.output_text)


```

```
Output items: ['reasoning', 'message']
Answer: A CPU has a few powerful cores optimized for sequential general-purpose
tasks, while a GPU has thousands of smaller cores designed to process many simple
operations in parallel, making it ideal for graphics and AI workloads.
```

## 图像在接受图像的模型将它们视为消息的 `image_url` 部分。
URL 可以是链接（如此处所示），也可以是 base64
[数据网址](https://developer.mozilla.org/en-US/docs/Web/URI/Reference/Schemes/data)
对于本地文件。
[本页](https://modal.com/docs/guide/model-api-pricing)
列出每个模型接受的输入类型。

```python
IMAGE_URL = "https://modal-cdn.com/golden-gate-bridge.jpg"


def describe_image(client, model: str):
    completion = client.chat.completions.create(
        model=model,
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": "Describe this image in one sentence."},
                    {"type": "image_url", "image_url": {"url": IMAGE_URL}},
                ],
            }
        ],
    )
    print(completion.choices[0].message.content)


```

![金门大桥](https://modal-cdn.com/golden-gate-bridge.jpg)

```
The iconic Golden Gate Bridge with its distinctive orange-red towers and suspension
cables stretches across calm blue waters in San Francisco, framed by green hills and
a partly cloudy sky, with a brick building visible in the foreground.
```

## 视频输入

视频的工作方式相同，但有一个 `video_url` 部分。
我们发送一个短片并询问其中发生了什么。

```python
VIDEO_URL = "https://modal-cdn.com/cliff_jumping.mp4"


def describe_video(client, model: str):
    completion = client.chat.completions.create(
        model=model,
        messages=[
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": "What happens in this video?"},
                    {"type": "video_url", "video_url": {"url": VIDEO_URL}},
                ],
            }
        ],
    )
    print(completion.choices[0].message.content)


```

<video controls muted>
<source src="https://modal-cdn.com/cliff_jumping.mp4" type="video/mp4">
</video>

```
The video begins with a first-person perspective as the camera operator points
toward a shirtless young man standing near a stone building (00:00-00:03). The young
man then turns and begins to run. He sprints past a group of onlookers who are
filming him with their phones and cameras (00:05). Reaching the edge of a high cliff
overlooking the ocean, he leaps off, diving into the water far below (00:06-00:07).
Shortly after, the person holding the camera runs to the edge and jumps off the
cliff as well, capturing the fall toward the water from a first-person view (00:08).
```

## 获取结构化输出

当您的代码使用回复时，请求与架构匹配的 JSON。
传递 [Pydantic](https://docs.pydantic.dev) 模型作为 `text_format`
客户端返回解析为它的实例的回复。
我们在这里使用响应 API。
文本、图像、流媒体、工具调用和结构化输出
所有这些都可以使用任一 API，因此请使用您喜欢的 API。

```python
def extract(client, model: str):
    from pydantic import BaseModel

    class Model(BaseModel):
        name: str
        developer: str
        parameters_in_billions: float
        open_weights: bool

    response = client.responses.parse(
        model=model,
        instructions="Extract the model details.",
        input="GLM 5.4 is an open-weight model from Z.ai, with about 750 billion parameters.",
        text_format=Model,
    )
    print(repr(response.output_parsed))


```

```
Model(name='GLM 5.4', developer='Z.ai', parameters_in_billions=750.0, open_weights=True)
```

## 构建一个调用工具的代理

代理是一个循环调用工具的模型。
我们使用 JSON 模式向模型描述每个工具。
当模型想要使用一个时，它会回复 `tool_calls` 而不是答案。
我们运行匹配的 Python 函数，将结果添加到对话中，
并再次提问，直到模型回答为止。

我们的代理有两个工具。天气来自一张小桌子
这样这个例子每次都会给出相同的答案。

```python
WEATHER = {"Halifax": -3, "San Francisco": 14, "Singapore": 31}  # degrees Celsius


def get_weather(city: str) -> str:
    if city not in WEATHER:
        return f"No weather data for {city}."
    return f"{WEATHER[city]} degrees Celsius"


def celsius_to_fahrenheit(celsius: float) -> str:
    return f"{celsius * 9 / 5 + 32:.1f} degrees Fahrenheit"


TOOLS = {"get_weather": get_weather, "celsius_to_fahrenheit": celsius_to_fahrenheit}

TOOL_SCHEMAS = [
    {
        "type": "function",
        "function": {
            "name": "get_weather",
            "description": "Get the current temperature in a city.",
            "parameters": {
                "type": "object",
                "properties": {"city": {"type": "string"}},
                "required": ["city"],
            },
        },
    },
    {
        "type": "function",
        "function": {
            "name": "celsius_to_fahrenheit",
            "description": "Convert a temperature from Celsius to Fahrenheit.",
            "parameters": {
                "type": "object",
                "properties": {"celsius": {"type": "number"}},
                "required": ["celsius"],
            },
        },
    },
]

```循环中的每个请求都会重复到目前为止的对话。
`Modal-Routing-Affinity-Key` 标头告诉 Modal
[将这些请求路由到同一个地方](https://modal.com/docs/guide/endpoints#affinity-routing),
较早的回合已经被缓存。缓存的输入令牌更便宜且更快。
每次对话使用一键。

```python
def run_agent(client, model: str, question: str, max_turns: int = 10) -> str:
    messages = [{"role": "user", "content": question}]
    headers = {"Modal-Routing-Affinity-Key": str(uuid.uuid4())}
    for _ in range(max_turns):
        completion = client.chat.completions.create(
            model=model, messages=messages, tools=TOOL_SCHEMAS, extra_headers=headers
        )
        message = completion.choices[0].message
        messages.append(message)  # send the reply back unchanged, reasoning included
        if not message.tool_calls:
            return message.content
        for tool_call in message.tool_calls:
            name, arguments = tool_call.function.name, tool_call.function.arguments
            try:
                result = TOOLS[name](**json.loads(arguments))
            except Exception as error:  # tell the model, so it can try again
                result = f"error: {error!r}"
            print(f"  {name}({arguments}) -> {result}")
            messages.append(
                {"role": "tool", "tool_call_id": tool_call.id, "content": result}
            )
    return "Ran out of turns."


```

## 把它们放在一起

我们使用 GLM 5.4 运行每个部分，并使用代理完成。

```python
QUESTION = "Which is warmer right now, Halifax or Singapore? Give both temperatures in Fahrenheit."


def demo():
    client = connect()
    sections = {
        "Text in, text out": chat,
        "Stream the reply": stream,
        "Use the Responses API": respond,
        "Image in": describe_image,
        "Video in": describe_video,
        "Get structured output": extract,
    }
    for title, section in sections.items():
        print(f"\n## {title}")
        section(client, MODEL)

    print("\n## Agent")
    print("Answer:", run_agent(client, MODEL, QUESTION))


def main():
    create_model_api_if_missing()
    demo()


```

运行示例：

```bash
uv run --script llm_inference_quickstart.py
```

该代理查找两个温度，进行转换，然后回答：

```
## Agent
  get_weather({"city": "Halifax"}) -> -3 degrees Celsius
  get_weather({"city": "Singapore"}) -> 31 degrees Celsius
  celsius_to_fahrenheit({"celsius": -3}) -> 26.6 degrees Fahrenheit
  celsius_to_fahrenheit({"celsius": 31}) -> 87.8 degrees Fahrenheit
Answer: Singapore is much warmer right now.

- **Halifax:** 26.6°F (-3°C)
- **Singapore:** 87.8°F (31°C)

That's a difference of about 61°F.
```

## 后续步骤

* **连接编码代理。** OpenCode、Codex、Claude Code、Hermes Agent 等
  可以使用模型 API 作为他们的模型。
请参阅[代理集成](https://modal.com/docs/guide/endpoint-integrations)。
* **使用 Anthropic SDK。** 模型 API 还支持 Anthropic 兼容
  消息 API 位于 `/v1/messages`。
* **在欧洲保持推理。** [欧盟型号](https://modal.com/docs/guide/model-apis#eu-models)
  将推理流量保持在欧洲经济区内。
* **移动到专用容量。** [端点](https://modal.com/docs/guide/endpoints)
  在为您保留的 GPU 上提供模型或您自己的微调权重，
  按计算而不是代币计费。
  您可以将本示例中的客户端代码与端点重用
  基本 URL 和模型名称。
  端点是一个模态应用程序，因此您可以
  [查看其生成源码](https://modal.com/docs/guide/endpoints#view-the-generated-source)
  并将其复制到您自己的应用程序中以自定义服务代码。
  请参阅[此示例](https://modal.com/docs/examples/llm_endpoint)
  有关创建和测试端点的更多信息。

## 清理

模型 API 按令牌计费，因此闲置时无需任何费用。
当你不再需要它时停止它：

```bash
modal endpoint stop example-glm-5-4
```

## 附录

我们包含以下代码用于测试目的。
它在模态 [函数](https://modal.com/docs/guide/functions) 中运行示例，
它从 [Modal Secret](https://modal.com/docs/guide/secrets) 获取代理令牌。

```python
app = modal.App("example-model-apis")

image = modal.Image.debian_slim(python_version="3.12").uv_pip_install("openai==2.54.0")

proxy_token_secret = modal.Secret.from_name(
    "example-proxy-token",
    required_keys=["MODAL_PROXY_TOKEN_ID", "MODAL_PROXY_TOKEN_SECRET"],
)


@app.function(image=image, secrets=[proxy_token_secret], timeout=20 * MINUTES)
def remote_demo():
    demo()


@app.local_entrypoint()
def test():
    create_model_api_if_missing()
    remote_demo.remote()


if __name__ == "__main__":
    main()

```