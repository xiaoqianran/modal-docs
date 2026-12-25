<!-- modal-docs: machine-translated zh-CN from English source -->

# 图片：安装包

[Image](https://modal.com/docs/guide/images) 定义您的代码运行的环境：
系统包、Python 包、环境变量等等。
第一次运行需要更长的时间，因为 Modal 构建了图像。
后来的运行速度要快得多，因为 Modal [重用缓存的图像](https://modal.com/docs/guide/images#image-caching-and-rebuilds)
直到你改变它。

这个使用 Wea​​syPrint 制作 PDF 收据，WeasyPrint 是一个需要 Pango 系统库的 Python 包。

```python
from pathlib import Path

import modal

app = modal.App("example-basic-images")

image = (
    modal.Image.debian_slim(python_version="3.12")
    .apt_install("libpangoft2-1.0-0")
    .uv_pip_install("weasyprint==70.0")
)


@app.function(image=image)
def make_receipt(html: str) -> bytes:
    import weasyprint  # installed in the Image, not on your machine

    print("Making a receipt")
    return weasyprint.HTML(string=html).write_pdf()


@app.local_entrypoint()
def main():
    pdf = make_receipt.remote("<h1>Thanks for your order!</h1><p>1 laptop</p>")
    output_path = Path("/tmp/receipt.pdf")
    output_path.write_bytes(pdf)
    print(f"Saved {output_path}")


```

运行此命令：

```bash
modal run basic_images.py
```

要查看图像内部，请在其中打开一个 shell：

```bash
modal shell basic_images.py
```