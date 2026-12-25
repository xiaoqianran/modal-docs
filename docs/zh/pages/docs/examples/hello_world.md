<!-- modal-docs: machine-translated zh-CN from English source -->

#你好，世界

如果您之前没有使用过 Modal，请先[设置](https://modal.com/docs/guide/getting-started)。

模态 [App](https://modal.com/docs/guide/apps) 将属于一起的功能、服务器和沙箱分组。
`@app.function()`装饰器将Python函数作为模态[函数](https://modal.com/docs/guide/functions)添加到App中，
当您使用 `.remote()` 调用它时，它会在云端运行。
它是如此快速和简单，输出直接显示在您的终端中，
感觉就像您的代码在本地运行。
但是`hello`中的`print`运行在云中的容器中，Modal将日志流回给您。

```python
import modal

app = modal.App("example-hello-world")


@app.function()
def hello(name: str) -> str:
    print("This runs in the cloud")
    return f"Hello, {name}!"


@app.local_entrypoint()
def main():
    print(hello.remote("world"))


```

运行此命令：

```bash
modal run hello_world.py
```

然后尝试更改代码，例如将 `"world"` 替换为您自己的名字，然后再次运行。