<!-- modal-docs: machine-translated zh-CN from English source -->

# 沙箱：运行不受信任的代码

[沙盒](https://modal.com/docs/guide/sandboxes) 是您的程序在运行时创建的容器，
这样您就可以在其中运行命令。
这与 [Function](https://modal.com/docs/guide/functions) 不同，
您可以提前定义并使用输入进行调用。

使用沙箱运行您不信任的代码，例如法学硕士编写的代码。
该代码没有网络访问权限，如果代码运行超过五秒，就会停止代码。

```python
# /// script
# requires-python = ">=3.12"
# dependencies = ["modal~=1.7.1"]
# ///
```

```python
import modal

untrusted_code = "print(sum(range(10)))"

app = modal.App.lookup("example-basic-sandboxes", create_if_missing=True)
sandbox = modal.Sandbox.create(app=app, block_network=True)

process = sandbox.exec("python", "-c", untrusted_code, timeout=5)
print(process.stdout.read())  # 45

sandbox.terminate()

```

该脚本在您的计算机上运行，并且 [`uv`](https://docs.astral.sh/uv/) 安装它所需的内容：

```bash
uv run --script basic_sandboxes.py
```