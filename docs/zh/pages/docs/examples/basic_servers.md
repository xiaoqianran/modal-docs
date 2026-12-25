<!-- modal-docs: machine-translated zh-CN from English source -->

# 服务器：提供 HTTP 请求

[服务器](https://modal.com/docs/guide/servers) 在云端运行一个 Web 服务器并为其提供一个 URL。
它适用于任何使用 HTTP 的服务器。
在用 `@modal.enter()` 装饰的方法中启动你的方法，并让它监听 `port`。
本示例使用Python的内置文件服务器。

```python
import subprocess

import modal

app = modal.App("example-basic-servers")


@app.server(port=8000)
class FileServer:
    @modal.enter()
    def start(self):
        subprocess.Popen(["python", "-m", "http.server", "8000"])


```

启动服务器并使其保持运行，然后从第二个终端请求此示例自己的源文件：

```bash
modal serve basic_servers.py
modal curl https://your-server-url/basic_servers.py
```

服务器默认不公开，因此请求需要[代理令牌](https://modal.com/docs/guide/webhook-proxy-auth)。
`modal curl` 通过使用您的模态登录来解决这个问题。
如果一开始出现错误，则服务器可能仍在启动，因此请稍等片刻，然后重试。

要尽可能将客户端的请求发送到同一个容器，请参阅[亲和性路由](https://modal.com/docs/examples/server_affinity)。