<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用 Parakeet 进行流式音频转录

此示例演示了如何使用 Parakeet ASR 模型在 Modal 上将语音流式传输到文本。

[鹦鹉](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/asr/models.html#parakeet)
是使用 [NVIDIA 的 NeMo 框架](https://docs.nvidia.com/nemo-framework/user-guide/latest/overview.html) 构建的 ASR 模型系列的名称。
我们将向您展示如何使用 Parakeet 在 Modal GPU 上进行流式音频转录，
使用简单的 Python 和浏览器客户端。

此示例使用 `nvidia/parakeet-tdt-0.6b-v2` 模型，截至 2025 年 6 月，该模型位于
Hugging Face 的 [开放 ASR 排行榜](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) 名列前茅。

要尝试从您的终端进行转录，
向 `modal run` 提供 `.wav` 文件的 URL：```bash
modal run 05_inference/speech-to-text/streaming_parakeet.py --audio-url="https://github.com/voxserv/audio_quality_testing_samples/raw/refs/heads/master/mono_44100/156550__acclivity__a-dream-within-a-dream.wav"
```

您应该看到如下所示的输出：

```bash
🎤 Starting Transcription
A Dream Within A Dream Edgar Allan Poe
take this kiss upon the brow, And in parting from you now, Thus much let me avow You are not wrong who deem That my days have been a dream.
...
```

运行可以从任何浏览器访问的 Web 服务并不困难 - Modal 可以在单个应用程序中处理前端和后端的部署！
就跑

```bash
modal serve 05_inference/speech-to-text/streaming_parakeet.py
```

并转到终端中打印的链接。

完整的前端代码可以在[此处](https://github.com/modal-labs/modal-examples/tree/main/05_inference/speech-to-text/streaming-parakeet-frontend/)找到。

## 设置

```python
import asyncio
import os
import sys
from pathlib import Path

import modal

app = modal.App("example-streaming-parakeet")

```

## 模型权重缓存容量

我们使用[Modal Volume](https://modal.com/docs/guide/volumes)来缓存模型权重。
这使我们能够避免每次启动新实例时都下载模型权重。

有关在 Modal 上存储模型的更多信息，请参阅[本指南](https://modal.com/docs/guide/model-weights)。

```python
model_cache = modal.Volume.from_name("parakeet-model-cache", create_if_missing=True)

```
## 配置依赖

该模型在 Modal 上的容器内远程运行。我们可以定义环境
并在该容器的 [`Image`](https://modal.com/docs/guide/images) 中安装我们的 Python 依赖项。

对于像 NeMO 这样的挑剔设置，我们建议使用 Docker Hub 中的官方 NVIDIA CUDA Docker 映像。
您需要使用 `add_python` 选项安装 Python 和 pip，因为图像
默认情况下没有这些。

此外，我们安装`ffmpeg`来处理音频数据，并安装`fastapi`来创建一个网络
我们的 WebSocket 的服务器。

```python
image = (
    modal.Image.from_registry(
        "nvidia/cuda:12.8.0-cudnn-devel-ubuntu22.04", add_python="3.12"
    )
    .env(
        {
            "HF_XET_HIGH_PERFORMANCE": "1",
            "HF_HOME": "/cache",  # cache directory for Hugging Face models
            "DEBIAN_FRONTEND": "noninteractive",
            "CXX": "g++",
            "CC": "g++",
        }
    )
    .apt_install("ffmpeg")
    .uv_pip_install(
        "hf_transfer==0.1.9",
        "huggingface-hub==0.36.0",
        "nemo_toolkit[asr]==2.3.2",
        "cuda-python==12.8.0",
        "fastapi==0.115.12",
        "numpy<2",
        "pyarrow==20.0.0",
        "pydub==0.25.1",
    )
    .entrypoint([])  # silence chatty logs by container on start
    .add_local_dir(  # changes fastest, so make this the last layer
        Path(__file__).parent / "streaming-parakeet-frontend",
        remote_path="/frontend",
    )
)

```

## 在 Modal 上实现流式音频转录现在我们准备好实施转录了。我们将推理包装在 [`modal.Cls`](https://modal.com/docs/guide/lifecycle-functions) 中
确保在新容器启动时加载模型，然后将其移动到 GPU。

关于此代码的一些注释：

* `transcribe` 方法获取音频数据字节并返回转录文本。
* `web` 方法使用 [`modal.asgi_app`](https://modal.com/docs/reference/modal.asgi_app#modalasgi_app) 创建一个 FastAPI 应用程序，该应用程序提供服务
  用于流式传输音频转录的 [WebSocket](https://modal.com/docs/guide/webhooks#websockets) 端点和用于从麦克风转录音频的浏览器前端。
* `run_with_queue` 方法采用 [`modal.Queue`](https://modal.com/docs/reference/modal.Queue) 并在本地机器和 GPU 容器之间传递音频数据和转录。
Parakeet 非常努力地将所有内容转录成英语！
因此，当它在无声音频下运行时，它往往会输出“是的”或“嗯嗯”等话语。
我们使用`pydub`的静音检测对服务器中传入的音频进行预处理，
确保我们不会将沉默传递到我们的模型中。

```python
END_OF_STREAM = (
    b"END_OF_STREAM_8f13d09"  # byte sequence indicating a stream is finished
)


@app.cls(volumes={"/cache": model_cache}, gpu="a10g", image=image)
@modal.concurrent(max_inputs=14, target_inputs=10)
class ParakeetModel:
    @modal.enter()
    def load(self):
        import logging

        import nemo.collections.asr as nemo_asr

        # silence chatty logs from nemo
        logging.getLogger("nemo_logger").setLevel(logging.CRITICAL)

        self.model = nemo_asr.models.ASRModel.from_pretrained(
            model_name="nvidia/parakeet-tdt-0.6b-v2"
        )

    def transcribe(self, audio_bytes: bytes) -> str:
        import numpy as np

        audio_data = np.frombuffer(audio_bytes, dtype=np.int16).astype(np.float32)

        with NoStdStreams():  # hide output, see https://github.com/NVIDIA/NeMo/discussions/3281#discussioncomment-2251217
            output = self.model.transcribe([audio_data])

        return output[0].text

    @modal.method()
    async def handle_audio_chunk(
        self,
        chunk: bytes,
        audio_segment,
        silence_thresh=-45,  # dB
        min_silence_len=1000,  # ms
    ):
        from pydub import AudioSegment, silence

        new_audio_segment = AudioSegment(
            data=chunk,
            channels=1,
            sample_width=2,
            frame_rate=TARGET_SAMPLE_RATE,
        )

        # append the new audio segment to the existing audio segment
        audio_segment += new_audio_segment

        # detect windows of silence
        silent_windows = silence.detect_silence(
            audio_segment,
            min_silence_len=min_silence_len,
            silence_thresh=silence_thresh,
        )

        # if there are no silent windows, continue
        if len(silent_windows) == 0:
            return audio_segment, None

        # get the last silent window because
        # we want to transcribe until the final pause
        last_window = silent_windows[-1]

        # if the entire audio segment is silent, reset the audio segment
        if last_window[0] == 0 and last_window[1] == len(audio_segment):
            audio_segment = AudioSegment.empty()
            return audio_segment, None

        # get the segment to transcribe: beginning until last pause
        segment_to_transcribe = audio_segment[: last_window[1]]

        # remove the segment to transcribe from the audio segment
        audio_segment = audio_segment[last_window[1] :]
        try:
            text = self.transcribe(segment_to_transcribe.raw_data)
            return audio_segment, text
        except Exception as e:
            print("❌ Transcription error:", e)
            raise e

    @modal.method()
    async def run_with_queue(self, q: modal.Queue):
        from pydub import AudioSegment

        # initialize an empty audio segment
        audio_segment = AudioSegment.empty()

        try:
            while True:
                # receive a chunk of audio data and convert it to an audio segment
                chunk = await q.get.aio(partition="audio")

                if chunk == END_OF_STREAM:
                    await q.put.aio(END_OF_STREAM, partition="transcription")
                    break

                audio_segment, text = await self.handle_audio_chunk.remote.aio(
                    chunk, audio_segment
                )
                if text:
                    await q.put.aio(text, partition="transcription")
        except Exception as e:
            print(f"Error handling queue: {type(e)}: {e}")
            return


@app.cls(image=image)
@modal.concurrent(max_inputs=100)
class WebServer:
    @modal.asgi_app()
    def web(self):
        from fastapi import FastAPI, Response, WebSocket
        from fastapi.responses import HTMLResponse
        from fastapi.staticfiles import StaticFiles

        web_app = FastAPI()
        web_app.mount("/static", StaticFiles(directory="/frontend"))

        @web_app.get("/status")
        async def status():
            return Response(status_code=200)

        # serve frontend
        @web_app.get("/")
        async def index():
            return HTMLResponse(content=open("/frontend/index.html").read())

        @web_app.websocket("/ws")
        async def run_with_websocket(ws: WebSocket):
            from fastapi import WebSocketDisconnect

            await ws.accept()

            from pydub import AudioSegment

            model = ParakeetModel()

            # initialize an empty audio segment
            audio_segment = AudioSegment.empty()

            try:
                while True:
                    # receive a chunk of audio data and convert it to an audio segment
                    chunk = await ws.receive_bytes()
                    if chunk == END_OF_STREAM:
                        await ws.send_bytes(END_OF_STREAM)
                        break
                    (
                        audio_segment,
                        text,
                    ) = await model.handle_audio_chunk.remote.aio(chunk, audio_segment)
                    if text:
                        await ws.send_text(text)
            except Exception as e:
                if not isinstance(e, WebSocketDisconnect):
                    print(f"Error handling websocket: {type(e)}: {e}")
                try:
                    await ws.close(code=1011, reason="Internal server error")
                except Exception as e:
                    print(f"Error closing websocket: {type(e)}: {e}")

        return web_app


```

## 从本地 Python 客户端运行转录

接下来，让我们使用 [`local_entrypoint`](https://modal.com/docs/reference/modal.App#local_entrypoint) 测试模型，该模型将音频数据流式传输到服务器并打印
当它们到达时，将转录内容发送到我们的终端。

不像浏览器前端那样使用 WebSocket 端点，
我们将使用 [`modal.Queue`](https://modal.com/docs/reference/modal.Queue)
在我们的本地机器和 GPU 容器之间传递音频数据和转录。

```python
AUDIO_URL = "https://github.com/voxserv/audio_quality_testing_samples/raw/refs/heads/master/mono_44100/156550__acclivity__a-dream-within-a-dream.wav"
TARGET_SAMPLE_RATE = 16_000
CHUNK_SIZE = 16_000  # send one second of audio at a time


@app.local_entrypoint()
async def main(audio_url: str = AUDIO_URL):
    from urllib.request import urlopen

    print(f"🌐 Downloading audio file from {audio_url}")
    audio_bytes = urlopen(audio_url).read()
    print(f"🎧 Downloaded {len(audio_bytes)} bytes")

    audio_data = preprocess_audio(audio_bytes)

    print("🎤 Starting Transcription")
    async with modal.Queue.ephemeral() as q:
        await ParakeetModel().run_with_queue.spawn.aio(q)
        send = asyncio.create_task(send_audio(q, audio_data))
        recv = asyncio.create_task(receive_text(q))
        await asyncio.gather(send, recv)
    print("✅ Transcription complete!")


```

以下是协调流音频和接收转录的两个函数。

`send_audio` 以轻微延迟传输音频数据块，
就好像它是从实时源（如麦克风）流式传输的。
`receive_text` 等待转录文本到达并打印它。

```python
async def send_audio(q, audio_bytes):
    for chunk in chunk_audio(audio_bytes, CHUNK_SIZE):
        await q.put.aio(chunk, partition="audio")
        await asyncio.sleep(CHUNK_SIZE / TARGET_SAMPLE_RATE / 8)
    await q.put.aio(END_OF_STREAM, partition="audio")


async def receive_text(q):
    while True:
        message = await q.get.aio(partition="transcription")
        if message == END_OF_STREAM:
            break

        print(message)


```

## 附录

本示例中的其余代码是样板文件，
主要用于处理Parakeet 的输入格式。

```python
def preprocess_audio(audio_bytes: bytes) -> bytes:
    import array
    import io
    import wave

    with wave.open(io.BytesIO(audio_bytes), "rb") as wav_in:
        n_channels = wav_in.getnchannels()
        sample_width = wav_in.getsampwidth()
        frame_rate = wav_in.getframerate()
        n_frames = wav_in.getnframes()
        frames = wav_in.readframes(n_frames)

    # Convert frames to array based on sample width
    if sample_width == 1:
        audio_data = array.array("B", frames)  # unsigned char
    elif sample_width == 2:
        audio_data = array.array("h", frames)  # signed short
    elif sample_width == 4:
        audio_data = array.array("i", frames)  # signed int
    else:
        raise ValueError(f"Unsupported sample width: {sample_width}")

    # Downmix to mono if needed
    if n_channels > 1:
        mono_data = array.array(audio_data.typecode)
        for i in range(0, len(audio_data), n_channels):
            chunk = audio_data[i : i + n_channels]
            mono_data.append(sum(chunk) // n_channels)
        audio_data = mono_data

    # Resample to 16kHz if needed
    if frame_rate != TARGET_SAMPLE_RATE:
        ratio = TARGET_SAMPLE_RATE / frame_rate
        new_length = int(len(audio_data) * ratio)
        resampled_data = array.array(audio_data.typecode)

        for i in range(new_length):
            # Linear interpolation
            pos = i / ratio
            pos_int = int(pos)
            pos_frac = pos - pos_int

            if pos_int >= len(audio_data) - 1:
                sample = audio_data[-1]
            else:
                sample1 = audio_data[pos_int]
                sample2 = audio_data[pos_int + 1]
                sample = int(sample1 + (sample2 - sample1) * pos_frac)

            resampled_data.append(sample)

        audio_data = resampled_data

    return audio_data.tobytes()


def chunk_audio(data: bytes, chunk_size: int):
    for i in range(0, len(data), chunk_size):
        yield data[i : i + chunk_size]


class NoStdStreams(object):
    def __init__(self):
        self.devnull = open(os.devnull, "w")

    def __enter__(self):
        self._stdout, self._stderr = sys.stdout, sys.stderr
        self._stdout.flush(), self._stderr.flush()
        sys.stdout, sys.stderr = self.devnull, self.devnull

    def __exit__(self, exc_type, exc_value, traceback):
        sys.stdout, sys.stderr = self._stdout, self._stderr
        self.devnull.close()

```