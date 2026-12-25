<!-- modal-docs: machine-translated zh-CN from English source -->

# Schedules：在计时器上运行

给一个函数一个[计划](https://modal.com/docs/guide/cron)并部署它。
然后 Modal 会按时运行它，而您的机器上不会运行任何内容。
此示例每小时检查网站是否正常运行。

```python
from urllib.request import urlopen

import modal

app = modal.App("example-basic-schedules")


@app.function(schedule=modal.Cron("0 * * * *"))
def check_website():
    url = "https://example.com"
    print(url, urlopen(url).status)


```

运行一次进行尝试，然后部署它以启动计划。停止应用程序以结束它。

```bash
modal run basic_schedules.py
modal deploy basic_schedules.py
modal app stop example-basic-schedules
```