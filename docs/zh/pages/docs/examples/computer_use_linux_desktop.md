<!-- modal-docs: machine-translated zh-CN from English source -->

# 在沙箱中使用 Linux 桌面构建计算机使用代理

计算机使用代理以与人相同的方式操作计算机：
它查看屏幕，然后单击、键入、拖动等。

此示例仅使用 Modal 从头开始​​构建计算机使用代理。
它有两个部分：

* *计算机* 是一个 Linux 桌面
  [模态沙箱](https://modal.com/docs/guide/sandboxes)。代理人的行动
  （截图、单击、滚动、拖动、键入、按一个键）都是一个命令
  使用 `Sandbox.exec` 运行。它们与您在其他地方找到的操作相同
  计算机使用工具包，例如 Anthropic 的
  [电脑使用工具](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)以及 [OSWorld](https://github.com/xlang-ai/OSWorld) 基准测试。
  沙箱是您定义的容器，因此桌面及其应用程序
  它的行为都是由你来改变的。
* *代理*是一个循环
  [模态函数](https://modal.com/docs/guide/functions) 显示
  屏幕截图到多模式 LLM 并运行它选择的操作。
  LLM 在 [模型 API](https://modal.com/docs/guide/model-apis) 上运行：
  Modal 提供开放权重模型，您按代币付费。
  交换不同的模型或您自己的循环并保持相同的桌面
  和行动。

## 设置

对模型 API 的请求通过
[代理令牌](https://modal.com/docs/guide/webhook-proxy-auth)。
创建一个，允许它在您运行此示例的环境中，
并将其存储在模态 [Secret](https://modal.com/docs/guide/secrets) 中：

```bash
modal workspace proxy-tokens create --name example-computer-use-token
modal workspace proxy-tokens allow wk-... <environment-name>
modal secret create example-proxy-token \
  MODAL_PROXY_TOKEN_ID=wk-... MODAL_PROXY_TOKEN_SECRET=ws-...
```

完成后，让我们把导入排除在外
并定义一个模态[App](https://modal.com/docs/guide/apps)。

```python
import base64
import json
import os
import subprocess
import sys
import time
import urllib.error
import urllib.request
from collections.abc import Callable
from pathlib import Path

import modal

app = modal.App("example-computer-use-linux-desktop")

MINUTES = 60  # seconds

```

## 从 Linux 软件包构建桌面

桌面需要屏幕和桌面环境来在其上绘制窗口。
[Xvfb](https://www.x.org/releases/current/doc/man/man1/Xvfb.1.xhtml) 是一个屏幕
只存在于内存中，[XFCE](https://xfce.org)是一个轻量级的
桌面环境。

代理人需要双手和眼睛。 `xdotool` 发送鼠标键盘事件
`scrot` 进行截图。

为了让我们可以观看，x11vnc 和 [noVNC](https://novnc.com) 服务于屏幕
到浏览器选项卡。代理不使用它们。最后，我们安装一些应用程序：文本编辑器、终端、画图
程序和网络浏览器。添加或交换您的代理所需的任何内容。

```python
image = (
    modal.Image.debian_slim(python_version="3.12")
    .apt_install(
        *["xvfb", "xfce4", "dbus-x11", "fonts-dejavu-core"],  # the desktop
        *["xdotool", "scrot"],  # the hands and the eyes
        *["x11vnc", "novnc", "websockify"],  # the live view
        *["mousepad", "xfce4-terminal", "kolourpaint", "firefox-esr"],  # applications
    )
    .run_commands("useradd --create-home agent")  # an ordinary user, not root
)

```

沙箱的入口点以该用户的身份依次启动每个部分。
一旦桌面出现在屏幕上，查看器就排在最后，
并留在前台以保持沙箱的活力。

```python
WIDTH, HEIGHT = 1024, 768
VIEWER_PORT = 6080
ENV = {"DISPLAY": ":0"}  # tells every program which screen to use

START_DESKTOP = f"""
set -euo pipefail
cd ~
Xvfb $DISPLAY -screen 0 {WIDTH}x{HEIGHT}x24 -ac -nolisten tcp &
until [ -S /tmp/.X11-unix/X0 ]; do sleep 0.1; done
dbus-launch --exit-with-session startxfce4 &
until xdotool search --onlyvisible --class xfdesktop >/dev/null 2>&1; do sleep 0.5; done
x11vnc -display $DISPLAY -forever -shared -nopw -localhost -rfbport 5900 -quiet &
exec websockify --web /usr/share/novnc {VIEWER_PORT} localhost:5900
"""

```

沙盒在其入口点运行后立即启动，这是之前
桌面出现在屏幕上。一个
[就绪探针](https://modal.com/docs/guide/sandboxes#readiness-probes)
是对 Modal 在沙箱内运行直至通过的检查。
我们检查查看器的端口是否接受连接。观看者是
入口点开始的最后一件事，所以一旦 `wait_until_ready` 返回，
整个桌面就起来了。

```python
def start_desktop() -> modal.Sandbox:
    sandbox = modal.Sandbox.create(
        *["runuser", "-u", "agent", "--", "bash", "-c", START_DESKTOP],
        app=app,
        image=image,
        env=ENV,
        cpu=2,
        memory=4096,
        timeout=30 * MINUTES,
        readiness_probe=modal.Probe.with_tcp(VIEWER_PORT),
    )
    sandbox.wait_until_ready(timeout=3 * MINUTES)
    return sandbox


```

## 从浏览器中观看桌面

[连接令牌](https://modal.com/docs/guide/sandbox-networking#connecting-to-sandboxes-with-http-and-websockets)
为我们提供了沙箱内端口的私人链接。
持有该链接的任何人都可以查看和控制桌面。
只要沙盒运行，它就可以工作，因此在代理工作时打开它。

```python
def live_view(sandbox: modal.Sandbox) -> str:
    credentials = sandbox.create_connect_token(port=VIEWER_PORT)
    return (
        f"{credentials.url}/vnc.html?autoconnect=1&resize=scale"
        f"&_modal_connect_token={credentials.token}"
    )


```

## 使用`Sandbox.exec`控制桌面

每个操作都是在沙箱内运行的一个命令。
这是代理和计算机之间的整个接口。

以下操作是一个起点。添加您想要的任何其他内容：
按住某个键，放大屏幕的一部分，启动
按名称或列出打开的窗口的应用程序。每条都是几行，
编码代理擅长制定`xdotool`细节。

```python
def run(sandbox: modal.Sandbox, *command) -> str:
    process = sandbox.exec(*map(str, command))
    output = process.stdout.read()
    if process.wait() != 0:
        raise RuntimeError(f"{command[0]} failed: {process.stderr.read()}")
    return output


def screenshot(sandbox: modal.Sandbox) -> bytes:
    """The screen as PNG bytes."""
    process = sandbox.exec("scrot", "--pointer", "-", text=False)
    return process.stdout.read()


BUTTONS = {"left": 1, "middle": 2, "right": 3}


def click(sandbox: modal.Sandbox, x: int, y: int, button: str = "left", count: int = 1):
    """Click the left, middle or right mouse button at a point. count=2 double-clicks."""
    click_button = ["click", "--repeat", count, BUTTONS[button]]
    run(sandbox, "xdotool", "mousemove", x, y, *click_button)


def move(sandbox: modal.Sandbox, x: int, y: int):
    """Move the mouse to a point without clicking, to hover over it."""
    run(sandbox, "xdotool", "mousemove", x, y)


def scroll(sandbox: modal.Sandbox, x: int, y: int, direction: str, notches: int = 3):
    """Turn the mouse wheel "up" or "down" at a point, a number of notches."""
    wheel = {"up": 4, "down": 5}[direction]
    run(sandbox, "xdotool", "mousemove", x, y, "click", "--repeat", notches, wheel)


def drag(sandbox: modal.Sandbox, x1: int, y1: int, x2: int, y2: int):
    """Press the left mouse button at one point, move to another, and release."""
    press, release = ["mousedown", 1, "sleep", 0.1], ["sleep", 0.1, "mouseup", 1]
    run(sandbox, "xdotool", "mousemove", x1, y1, *press, "mousemove", x2, y2, *release)


def type_text(sandbox: modal.Sandbox, text: str):
    """Type text into the window that has keyboard focus."""
    run(sandbox, "xdotool", "type", "--delay", 1, "--", text)


def press_key(sandbox: modal.Sandbox, key: str):
    """Press a key or shortcut by its xdotool name, like Return, Escape or ctrl+s."""
    run(sandbox, "xdotool", "key", "--", key)


def wait(sandbox: modal.Sandbox, seconds: float = 2):
    """Do nothing for up to ten seconds, while something loads."""
    time.sleep(min(seconds, 10))


```

这已经足以通过脚本使用计算机了。
在这里，我们打开文本编辑器，等待它的窗口，然后在其中输入。

```python
def scripted_demo(sandbox: modal.Sandbox) -> bytes:
    sandbox.exec("runuser", "-u", "agent", "--", "mousepad")
    run(sandbox, "xdotool", "search", "--sync", "--class", "mousepad")
    time.sleep(1)  # let the window finish drawing

    type_text(sandbox, "Hello from a Modal Sandbox!")
    press_key(sandbox, "ctrl+a")  # select what we typed

    png = screenshot(sandbox)
    assert png.startswith(b"\x89PNG"), "the screenshot is not a PNG"
    run(sandbox, "pkill", "mousepad")  # close the editor without saving
    return png


```

## 向多模式 LLM 展示屏幕

代理需要一个可以读取屏幕截图的模型。
我们使用【DeepSeek V4.1 Flash 1214 Fast】(https://modal.com/library/deepseek/deepseek-v4-1-flash-1214-fast)
通过模型 API。
一张截图大约有500个代币。默认任务的典型运行
成本不到一分钱。
模型 API 存在于环境中，直到您停止它，
因此，此示例的第一次运行会创建一个，稍后运行会重用它。

```python
MODEL = "deepseek-ai/DeepSeek-V4.1-Flash-1214-Fast"
ENDPOINT_NAME = "example-deepseek-v4-1-flash-1214-fast"


def create_endpoint_if_missing():
    command = [sys.executable, "-m", "modal", "endpoint"]
    endpoints = json.loads(
        subprocess.check_output([*command, "list", "--json"], text=True)
    )
    if not any(endpoint["name"] == ENDPOINT_NAME for endpoint in endpoints):
        subprocess.run(
            [*command, "create", "--shared", "--name", ENDPOINT_NAME, "--model", MODEL],
            check=True,
        )


```

我们将 Secret 附加到运行代理的函数中，
它将代理令牌放入其环境变量中。

```python
proxy_token_secret = modal.Secret.from_name(
    "example-proxy-token",
    required_keys=["MODAL_PROXY_TOKEN_ID", "MODAL_PROXY_TOKEN_SECRET"],
)


def proxy_token() -> str:
    return (
        f"{os.environ['MODAL_PROXY_TOKEN_ID']}.{os.environ['MODAL_PROXY_TOKEN_SECRET']}"
    )


```

新的模型 API 需要一些时间来获取其 URL 并开始回答，
所以我们要等到它列出它的型号。

```python
def wait_for_endpoint() -> str:
    server = modal.Server.from_name(f"ep-{ENDPOINT_NAME}", "Server")
    headers = {"Authorization": f"Bearer {proxy_token()}"}
    deadline = time.monotonic() + 5 * MINUTES
    while time.monotonic() < deadline:
        try:
            if url := server.get_url():
                request = urllib.request.Request(f"{url}/v1/models", headers=headers)
                with urllib.request.urlopen(request, timeout=10):
                    return url
        except urllib.error.HTTPError as error:
            if error.code in (401, 403):  # waiting will not fix a rejected token
                raise PermissionError("The Model API rejected the Proxy Token.")
        except (modal.exception.NotFoundError, urllib.error.URLError):
            pass
        time.sleep(2)
    raise TimeoutError(f"Model API {ENDPOINT_NAME!r} is not ready.")


```

模型 API 与 OpenAI 兼容，因此聊天完成请求
来自标准库的就是我们需要的所有客户端。
每个请求都包含说明、迄今为止的任务和一张屏幕截图。
我们请求返回 JSON 对象，如果模型繁忙则重试。

```python
def ask_model(url: str, system: str, prompt: str, png: bytes) -> dict:
    image_url = "data:image/png;base64," + base64.b64encode(png).decode()
    payload = {
        "model": MODEL,
        "messages": [
            {"role": "system", "content": system},
            {
                "role": "user",
                "content": [
                    {"type": "text", "text": prompt},
                    {"type": "image_url", "image_url": {"url": image_url}},
                ],
            },
        ],
        "response_format": {"type": "json_object"},
    }
    request = urllib.request.Request(
        f"{url}/v1/chat/completions",
        data=json.dumps(payload).encode(),
        headers={
            "Authorization": f"Bearer {proxy_token()}",
            "Content-Type": "application/json",
        },
    )
    for delay in (2, 5, 15):
        try:
            with urllib.request.urlopen(request, timeout=3 * MINUTES) as response:
                reply = json.load(response)
            return json.loads(reply["choices"][0]["message"]["content"])
        except urllib.error.HTTPError as error:
            if error.code not in (429, 503):
                raise
            time.sleep(delay)
    raise RuntimeError("The model is busy. Try again in a minute.")


```

## 将桌面交给代理

代理是一个循环：截取屏幕截图，要求模型执行一个操作，
运行它，重复。模型的动作是我们上面编写的 Python 函数。
我们在提示中描述它们，并在它选择一个时按名称查找它们。

```python
ACTIONS: dict[str, Callable] = {
    "click": click,
    "move": move,
    "scroll": scroll,
    "drag": drag,
    "type_text": type_text,
    "press_key": press_key,
    "wait": wait,
}

SYSTEM = f"""You operate a Linux desktop to complete a task.
Each turn you get a screenshot of the screen, which is {WIDTH}x{HEIGHT} pixels.
Give positions in pixels from the top-left corner of the screenshot.

Reply with one JSON object and nothing else, holding your thought,
the name of one action, and that action's arguments:
{{"thought": "<what you see and what you will do next>", "action": "click", "x": 512, "y": 384}}

Actions:
- click(x: int, y: int, button: str = "left", count: int = 1) - {click.__doc__}
- move(x: int, y: int) - {move.__doc__}
- scroll(x: int, y: int, direction: str, notches: int = 3) - {scroll.__doc__}
- drag(x1: int, y1: int, x2: int, y2: int) - {drag.__doc__}
- type_text(text: str) - {type_text.__doc__}
- press_key(key: str) - {press_key.__doc__}
- wait(seconds: float = 2) - {wait.__doc__}
- done(answer: str) - Finish, once the screenshot shows the task is complete.

Take one action per turn. You only see the current screen and your earlier thoughts."""

```

该模型只能看到当前的屏幕截图，因此它自己的早期注释
步骤就是它的记忆。

该循环在附加了代理令牌密钥的函数中运行。
它通过沙箱的ID找到桌面并从外部驱动它，
所以凭证永远不会进入沙箱。

```python
@app.function(secrets=[proxy_token_secret], timeout=30 * MINUTES)
def run_agent(sandbox_id: str, task: str, max_steps: int = 50) -> str:
    sandbox = modal.Sandbox.from_id(sandbox_id)
    url = wait_for_endpoint()
    notes: list[str] = []
    for step in range(1, max_steps + 1):
        prompt = f"Task: {task}\n\nYour steps so far:\n" + "\n".join(notes)
        arguments = ask_model(url, SYSTEM, prompt, screenshot(sandbox))
        thought, action = arguments.pop("thought", ""), arguments.pop("action", None)
        print(f"{step:>2}. {thought}\n    {action}({arguments})")

        if action == "done":
            return arguments.get("answer", "")
        try:
            ACTIONS[action](sandbox, **arguments)
            result = "ok"
        except Exception as error:  # tell the model, so it can try something else
            result = f"error: {error!r}"
        notes.append(f"{step}. {thought} -> {action}({arguments}): {result}")
        time.sleep(0.25)  # give the screen a moment to change
    return "Ran out of steps."


```
## 把它们放在一起

我们启动桌面，运行脚本演示，然后给代理一个任务：
找到终端，打开它，然后运行命令。
然后我们通过阅读要求的文件来检查它的工作
直接从沙箱中编写。

```python
TASK = "Open a terminal and use it to save the output of `uname -r` to the file /home/agent/kernel.txt"


@app.local_entrypoint()
def main(task: str = TASK):
    output_dir = Path("/tmp/computer-use-linux-desktop")
    output_dir.mkdir(exist_ok=True)
    create_endpoint_if_missing()

    sandbox = start_desktop()
    try:
        print(f"Watch the desktop live:\n{live_view(sandbox)}\n")

        (output_dir / "scripted.png").write_bytes(scripted_demo(sandbox))
        print(f"Typed into the text editor: {output_dir / 'scripted.png'}")

        print(f"\nTask: {task}")
        answer = run_agent.remote(sandbox.object_id, task)
        (output_dir / "agent.png").write_bytes(screenshot(sandbox))
        print(f"\nAgent finished: {answer}\nFinal screen: {output_dir / 'agent.png'}")

        if task == TASK:
            expected = run(sandbox, "uname", "-r")
            written = run(sandbox, "bash", "-c", "cat /home/agent/kernel.txt || true")
            print("Task", "succeeded." if written == expected else "failed.")
    finally:
        sandbox.terminate()


```

运行示例：

```bash
modal run computer_use_linux_desktop.py
```

它会打印实时视图的链接，然后打印代理执行的每个步骤。

## 给代理一个你自己的任务

桌面是真实的，因此代理不限于终端。
使用`--task`通过任何任务。容器镜像包括
[KolourPaint](https://apps.kde.org/kolourpaint/) 绘画程序，
因此您可以索取图纸并观看它出现在实时视图中：

```bash
modal run computer_use_linux_desktop.py \
  --task "Open KolourPaint and draw a house: a square with a triangle roof and a door."
```

## 清理

运行结束时沙箱将终止。模型 API 按以下计费
令牌并保留下来，以便下次运行可以重用它。完成后停止：

```bash
modal endpoint stop example-deepseek-v4-1-flash-1214-fast
```