<!-- modal-docs: machine-translated zh-CN from English source -->

# 功能：并行运行

使用 `.map()` 调用 [Function](https://modal.com/docs/guide/functions) 以在多个输入上并行运行它。
默认情况下，每个容器一次处理一个输入，因此 Modal 添加容器来共享工作
并在完成后将其删除。
您可以随时调整[运行多少个容器](https://modal.com/docs/guide/scale)
以及[每个人处理多少个输入](https://modal.com/docs/guide/concurrent-inputs)。

`.map()` 是[同步](https://modal.com/docs/guide/function-invocation-methods)：
您的程序等待结果，结果按照与输入相同的顺序返回。
尽管这里每个调用都需要一秒钟，但所有 100 个调用都在不到 100 秒的时间内完成
因为它们在许多容器中并行运行。

尝试使用 100 个输入运行它，然后将 `100` 更改为 `1000`
并观察终端中活动容器数量的增长。

```python
import time

import modal

app = modal.App("example-basic-functions")


@app.function()
def square(x: int) -> int:
    time.sleep(1)  # your real work goes here
    return x * x


@app.local_entrypoint()
def main():
    print(sum(square.map(range(100))))  # 328350


```

运行此命令：

```bash
modal run basic_functions.py
```