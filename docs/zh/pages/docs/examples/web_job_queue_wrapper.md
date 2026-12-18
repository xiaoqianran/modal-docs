<!-- modal-docs: machine-translated zh-CN from English source -->

# 为作业队列、提交、轮询和结果创建一个 Web 包装器

这个简单的教程向您展示如何创建可以使用的 API 端点
轮询您的请求的状态。

我们首先导入`modal`并定义一个[`App`](https://modal.com/docs/reference/modal.App)。

```python
import time

import modal

app = modal.App("example-web-job-queue-wrapper")

```

接下来，我们将创建一个虚拟后端服务，实际上您可以在此处插入 LLM 或 Diffusion 模型。
我们将添加人为延迟来模拟冷启动和长时间运行的任务。

```python
@app.cls()
class BackendService:
    @modal.enter()
    def enter(self):
        print("begin cold booting")
        time.sleep(10)
        print("end cold booting")

    @modal.method()
    def run(self, input_val: str):
        print(f"begin run with {input_val}")
        time.sleep(5)
        print(f"end run with {input_val}")
        return input_val[::-1]  # reverse the string


```

然后，我们可以定义一个Web Function，它将向后端服务提交请求
以及用于轮询或检索结果的其他 API 路由。

要异步提交作业，我们可以使用 ['spawn'](https://modal.com/docs/reference/modal.Function#spawn)，
返回一个 [`FunctionCall`](https://modal.com/docs/reference/modal.FunctionCall) 对象，表示
提交的作业。

然后我们可以通过调用轮询作业的状态
[`.get(timeout=0)`](https://modal.com/docs/reference/modal.FunctionCall#get) 上
`FunctionCall`，如果准备就绪则立即返回结果，否则立即返回
当作业仍在运行时引发 `TimeoutError`。

```python
@app.function(
    image=modal.Image.debian_slim().uv_pip_install("fastapi[standard]==0.116.0")
)
@modal.asgi_app()
@modal.concurrent(max_inputs=100)
def gateway():
    from fastapi import FastAPI, Request
    from modal.exception import OutputExpiredError

    web_app = FastAPI()

    service = BackendService()

    @web_app.post("/run")
    async def submit(request: Request):
        """Asynchronously submit a request to the backend service."""
        input_val = (await request.json())["input_val"]
        fc = service.run.spawn(input_val)
        return {"request_id": fc.object_id}

    @web_app.get("/requests/{request_id}/status")
    async def status(request_id: str):
        """Get the status of the request by polling for a result without blocking."""
        fc = modal.FunctionCall.from_id(request_id)
        try:
            await fc.get.aio(timeout=0)
            return {"status": "SUCCESS"}
        except OutputExpiredError:
            return {"status": "EXPIRED"}
        except TimeoutError:
            return {"status": "PENDING"}
        except Exception:
            return {"status": "FAILURE"}

    @web_app.get("/requests/{request_id}")
    async def result(request_id: str):
        fc = modal.FunctionCall.from_id(request_id)
        return {"response": await fc.get.aio()}

    return web_app


```

要测试这一点，您可以执行以下操作：

```bash
modal serve web_job_queue_wrapper.py
```

或者在本地运行测试：

```bash
modal run web_job_queue_wrapper.py::test_polling
```

```python
@app.local_entrypoint()
def test_polling():
    """Test the polling job queue by submitting a request and polling for results."""
    import json
    import urllib.parse
    import urllib.request

    # Get the deployed URL
    url = gateway.get_web_url()
    print(f"URL: {url}")

    # Submit request
    print("submitting request")
    data = json.dumps({"input_val": "Hello, world!"}).encode("utf-8")
    headers = {"Content-Type": "application/json"}
    req = urllib.request.Request(
        f"{url}/run", data=data, headers=headers, method="POST"
    )

    try:
        with urllib.request.urlopen(req) as response:
            result = json.loads(response.read().decode("utf-8"))
            request_id = result["request_id"]
            print(f"got request id: {request_id}, polling status")
    except Exception as e:
        print(f"Failed to submit request: {e}")
        return

    # Poll for status
    while True:
        try:
            with urllib.request.urlopen(
                f"{url}/requests/{request_id}/status"
            ) as response:
                data = json.loads(response.read().decode("utf-8"))
                if data["status"] == "SUCCESS":
                    print("request completed successfully")
                    break
                else:
                    print(f"request result is {data['status']}")
        except Exception as e:
            print(f"poll failed: {e}")
        time.sleep(1)

    # Retrieve result
    print("retrieving result")
    try:
        with urllib.request.urlopen(f"{url}/requests/{request_id}") as response:
            result = json.loads(response.read().decode("utf-8"))
            print(f"result is {result}")
            print("done")
    except Exception as e:
        print(f"Failed to retrieve result: {e}")

```