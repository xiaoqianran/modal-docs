<!-- modal-docs: machine-translated zh-CN from English source -->

# GPU：在 GPU 上运行代码

将 `gpu=` 添加到 Modal 原语，例如函数、服务器或沙箱，
在 [GPU](https://modal.com/docs/guide/gpu) 上运行它。
要使用 GPU，您的工作区需要[付款方式](https://modal.com/settings/billing)。

此示例运行 `nvidia-smi`，它会打印有关 GPU 的详细信息。
NVIDIA 驱动程序已安装，因此无需进行设置。

```python
import subprocess

import modal

app = modal.App("example-basic-gpus")


@app.function(gpu="L40S")
def check_gpu():
    subprocess.run(["nvidia-smi"], check=True)


@app.local_entrypoint()
def main():
    check_gpu.remote()


```

运行此命令：

```bash
modal run basic_gpus.py
```

要在 GPU 上运行模型，请参阅如何[将其权重存储在 Volume 中](https://modal.com/docs/guide/model-weights)
并[每个容器装载一次](https://modal.com/docs/guide/lifecycle-functions)。