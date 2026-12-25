<!-- modal-docs: machine-translated zh-CN from English source -->

# 卷：存储文件

[Volume](https://modal.com/docs/guide/volumes) 存储一次写入多次读取的文件，
例如数据集、模型权重和其他工件。
您可以在函数、服务器和沙箱等模态基元之间共享一个。
在此示例中，一个函数写入一个文件，另一个函数读取该文件。

```python
from pathlib import Path

import modal

app = modal.App("example-basic-volumes")
volume = modal.Volume.from_name("example-basic-volumes", create_if_missing=True)


@app.function(volumes={"/data": volume})
def write(text: str):
    Path("/data/hello.txt").write_text(text)
    # Modal also saves changes in the background every few seconds,
    # but `read` runs right after this, so save them now.
    volume.commit()


@app.function(volumes={"/data": volume})
def read() -> str:
    return Path("/data/hello.txt").read_text()


@app.local_entrypoint()
def main():
    write.remote("Hello from a Volume!")
    print(read.remote())


```

运行此命令，然后列出卷中的文件：

```bash
modal run basic_volumes.py
modal volume ls example-basic-volumes
```