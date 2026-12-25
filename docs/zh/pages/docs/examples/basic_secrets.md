<!-- modal-docs: machine-translated zh-CN from English source -->

# 秘密：传递凭证

将 API 密钥和密码保存在 [Secret](https://modal.com/docs/guide/secrets) 中，以防止 API 密钥和密码出现在您的代码中。
您可以为模态基元（例如函数、服务器和沙箱）提供 Secret，
并且您的代码将其读取为环境变量。

从命令行或在[仪表板](https://modal.com/secrets)中创建一次 Secret：

```bash
modal secret create example-secret GREETING=hello
```

```python
import os

import modal

app = modal.App("example-basic-secrets")
secret = modal.Secret.from_name("example-secret")


@app.function(secrets=[secret])
def greet() -> str:
    return os.environ["GREETING"]


@app.local_entrypoint()
def main():
    print(greet.remote())


```

运行此命令：

```bash
modal run basic_secrets.py
```