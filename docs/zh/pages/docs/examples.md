<!-- modal-docs: machine-translated zh-CN from English source -->

# 模态示例

按类别整理的模态示例。此页面的互动版本位于https://modal.com/docs/examples.

## 精选

- [部署兼容 OpenAI 的 LLM 服务](https://modal.com/docs/examples/llm_inference.md)：使用 OpenAI API 的直接替代品运行大型语言模型
- [优化每秒令牌数](https://modal.com/docs/examples/vllm_throughput.md)：最大化批量 LLM 处理中的吞吐量
- [使用 ESMFold2 设计蛋白质结合剂](https://modal.com/docs/examples/esmfold2_binder_design.md)：并行提出并评估数千个结合剂
- [使用 Whisper 批量转录语音](https://modal.com/docs/examples/batched_whisper.md)：将音频字节大规模转换为文本
- [大规模部署vibe编码](https://modal.com/docs/examples/modal-vibe.md)：为数千用户构建AI编码平台
- [部署真正的大型语言模型](https://modal.com/docs/examples/very_large_models.md)：服务具有数千亿参数的模型
- [使用 Flux Kontext 编辑图像](https://modal.com/docs/examples/image_to_image.md)：使用 SotA 扩散模型转换图像
- [使用 Boltz-2 折叠蛋白质](https://modal.com/docs/examples/boltz_predict.md)：使用 SotA 开源模型根据序列预测分子结构和结合亲和力
- [Serverless WebRTC](https://modal.com/docs/examples/webrtc_yolo.md)：实时流式传输网络摄像头镜头上的 YOLO 检测
- [对 LangGraph 代理的代码进行沙箱](https://modal.com/docs/examples/agent.md)：运行一个运行其自己的语言模型的 LLM 编码代理
- [服务扩散模型](https://modal.com/docs/examples/flux.md)：在 Modal 上服务 Flux，并优化以实现极快的推理
- [低延迟SGLang](https://modal.com/docs/examples/sglang_low_latency.md)：运行交互式语言模型应用程序
- [使用 Kyutai STT 转录语音](https://modal.com/docs/examples/streaming_kyutai_stt.md)：以语音速度传输转录文本
- [明星自定义音乐视频](https://modal.com/docs/examples/music-video-gen.md)：在你的脸上微调一个Wan2.1视频模型并并行运行它
- [制作音乐](https://modal.com/docs/examples/generate_music.md)：使用 ACE-Step 将提示变成音乐
- [RAG Chat with PDFs](https://modal.com/docs/examples/chat_with_pdf_vision.md)：使用 ColBERT 风格的多模态嵌入和视觉语言模型来回答有关文档的问题
- [使图像栩栩如生](https://modal.com/docs/examples/image_to_video.md)：提示生成视频模型为图像制作动画
- [构建蛋白质折叠仪表板](https://modal.com/docs/examples/esm3.md)：使用 ESM3、Molstar 和 Gradio 为蛋白质模型提供 Web UI
- [部署黑客新闻 Slackbot](https://modal.com/docs/examples/hackernews_alerts.md)：定期将新的黑客新闻帖子发布到 Slack
- [使用 Chai-1 折叠蛋白质](https://modal.com/docs/examples/chai1.md)：使用 SotA 开源模型根据序列预测分子结构
- [用于问答的检索增强生成（RAG）](https://modal.com/docs/examples/potus_speech_qanda.md)：构建一个可以引用其来源的问答网络功能
- [文档 OCR 作业队列](https://modal.com/docs/examples/doc_ocr_jobs.md)：使用 Modal 作为无限可扩展的作业队列，可以为来自 Web 应用程序的异步任务提供服务
- [S3 上 Parquet 文件的并行处理](https://modal.com/docs/examples/s3_bucket_mount.md)：并行分析来自纽约市出租车和豪华轿车委员会的数据

## 图像、视频和 3D

- [使用 Flux Kontext 编辑图像](https://modal.com/docs/examples/image_to_image.md)：使用 SotA 扩散模型转换图像
- [Serverless WebRTC](https://modal.com/docs/examples/webrtc_yolo.md)：实时流式传输网络摄像头镜头上的 YOLO 检测
- [服务扩散模型](https://modal.com/docs/examples/flux.md)：在 Modal 上服务 Flux，并优化以实现极快的推理
- [明星自定义音乐视频](https://modal.com/docs/examples/music-video-gen.md)：在你的脸上微调一个Wan2.1视频模型并并行运行它
- [使用 SGLang 运行视觉语言模型](https://modal.com/docs/examples/sglang_vlm.md)：提出有关图像的问题并从多模态模型中获取答案
- [使图像栩栩如生](https://modal.com/docs/examples/image_to_video.md)：提示生成视频模型为图像制作动画
- [使用 Blender 渲染视频](https://modal.com/docs/examples/blender_video.md)：使用 Blender 的 Python 接口跨多个处理器并行渲染动画 3D 场景
- [ControlNet Playgrounds](https://modal.com/docs/examples/controlnet_gradio_demos.md)：玩 ControlNet 项目中的所有 10 个演示 Gradio 应用程序
- [稳定的扩散CLI、API和Web UI](https://modal.com/docs/examples/text_to_image.md)：从您选择的界面生成具有扩散模型的图像
- [使用 YOLO 进行计算机视觉的微调和推理](https://modal.com/docs/examples/finetune_yolo.md)：定制和部署快如闪电的目标检测模型
- [文档 OCR 作业队列](https://modal.com/docs/examples/doc_ocr_jobs.md)：使用 Modal 作为无限可扩展的作业队列，可以为来自 Web 应用程序的异步任务提供服务
- [使用 Mochi 生成视频](https://modal.com/docs/examples/mochi.md)：使用 Mochi 根据提示生成人工智能驱动的短视频

## 微调

- [明星自定义音乐视频](https://modal.com/docs/examples/music-video-gen.md)：在你的脸上微调一个Wan2.1视频模型并并行运行它
- [使用 YOLO 进行计算机视觉的微调和推理](https://modal.com/docs/examples/finetune_yolo.md)：定制和部署快如闪电的目标检测模型
- [对领域词汇进行微调 Whisper](https://modal.com/docs/examples/fine_tune_asr.md)：通过微调提高专业词汇上 Whisper 转录的准确性
- [用代码画花](https://modal.com/docs/examples/paint_flowers.md)：使用RL训练模型用代码画水彩花
- [训练编码代理](https://modal.com/docs/examples/swe_gym.md)：使用 Modal 的 Tinker 兼容 API Spindle 在 SWE-Gym 上训练编码代理
- [让 LLM 更擅长数学](https://modal.com/docs/examples/miles_grpo.md)：在 DAPO-math-17k 上使用 Miles 和 GRPO 在两个 8×H100 节点上训练 Qwen3-4B

## 语言建模
- [部署兼容 OpenAI 的 LLM 服务](https://modal.com/docs/examples/llm_inference.md)：使用 OpenAI API 的直接替代品运行大型语言模型
- [优化每秒令牌数](https://modal.com/docs/examples/vllm_throughput.md)：最大化批量 LLM 处理中的吞吐量
- [部署真正的大型语言模型](https://modal.com/docs/examples/very_large_models.md)：服务具有数千亿参数的模型
- [低延迟SGLang](https://modal.com/docs/examples/sglang_low_latency.md)：运行交互式语言模型应用程序
- [使用 SGLang 运行视觉语言模型](https://modal.com/docs/examples/sglang_vlm.md)：询问有关图像的问题并从多模态模型中获取答案
- [RAG Chat with PDFs](https://modal.com/docs/examples/chat_with_pdf_vision.md)：使用 ColBERT 风格的多模态嵌入和视觉语言模型来回答有关文档的问题
- [用代码画花](https://modal.com/docs/examples/paint_flowers.md)：使用RL训练模型用代码画水彩花
- [训练编码代理](https://modal.com/docs/examples/swe_gym.md)：使用 Modal 的 Tinker 兼容 API Spindle 在 SWE-Gym 上训练编码代理
- [让 LLM 更擅长数学](https://modal.com/docs/examples/miles_grpo.md)：在 DAPO-math-17k 上使用 Miles 和 GRPO 在两个 8×H100 节点上训练 Qwen3-4B
- [并行化超参数扫描](https://modal.com/docs/examples/hp_sweep_gpt.md)：在 Modal 上并行运行大规模超参数扫描
- [使用 TEI 嵌入文档](https://modal.com/docs/examples/amazon_embeddings.md)：使用 Amazon 的文本嵌入推理 (TEI) 大规模生成文本嵌入

## 批处理
- [优化每秒令牌数](https://modal.com/docs/examples/vllm_throughput.md)：最大化批量 LLM 处理中的吞吐量
- [使用 Whisper 批量转录语音](https://modal.com/docs/examples/batched_whisper.md)：将音频字节大规模转换为文本
- [文档 OCR 作业队列](https://modal.com/docs/examples/doc_ocr_jobs.md)：使用 Modal 作为无限可扩展的作业队列，可以为来自 Web 应用程序的异步任务提供服务
- [使用Datasette发布交互式数据集](https://modal.com/docs/examples/cron_datasette.md)：使用Datasette在Modal上提供数据集探索UI
- [构建你自己的数据仓库](https://modal.com/docs/examples/dbt_duckdb.md)：使用Modal中的DuckDB和dbt构建一个简单的OLAP系统
- [S3 上 Parquet 文件的并行处理](https://modal.com/docs/examples/s3_bucket_mount.md)：并行分析来自纽约市出租车和豪华轿车委员会的数据
- [并行化超参数扫描](https://modal.com/docs/examples/hp_sweep_gpt.md)：在 Modal 上并行运行大规模超参数扫描
- [运行网络抓取工具](https://modal.com/docs/examples/webscraper.md)：使用 Modal 的无服务器执行并行抓取和抓取网站

## 音频

- [使用 Whisper 批量转录语音](https://modal.com/docs/examples/batched_whisper.md)：将音频字节大规模转换为文本
- [使用 Kyutai STT 转录语音](https://modal.com/docs/examples/streaming_kyutai_stt.md)：以语音速度传输转录文本
- [制作音乐](https://modal.com/docs/examples/generate_music.md)：使用 ACE-Step 将提示变成音乐
- [对领域词汇进行微调 Whisper](https://modal.com/docs/examples/fine_tune_asr.md)：通过微调提高专业词汇上 Whisper 转录的准确性
- [使用 Chatterbox 部署 TTS API](https://modal.com/docs/examples/chatterbox_tts.md)：使用 Chatterbox 提供文本转语音服务，以从文本生成自然音频

## 模态沙箱

- [大规模部署vibe编码](https://modal.com/docs/examples/modal-vibe.md)：为数千用户构建AI编码平台
- [对 LangGraph 代理的代码进行沙箱](https://modal.com/docs/examples/agent.md)：运行一个运行其自己的语言模型的 LLM 编码代理
- [构建有状态的沙盒代码解释器](https://modal.com/docs/examples/simple_code_interpreter.md)：在沙盒环境中执行不受信任的Python代码
- [安全运行不受信任的 Node.js、Ruby、PHP 等](https://modal.com/docs/examples/safe_code_execution.md)：在沙箱内以您选择的语言执行任意代码
- [运行沙盒 Jupyter 笔记本](https://modal.com/docs/examples/jupyter_sandbox.md)：设置沙盒 Jupyter 服务器并通过 API 发出命令

## 计算生物学

- [使用 ESMFold2 设计蛋白质结合剂](https://modal.com/docs/examples/esmfold2_binder_design.md)：并行提出并评估数千个结合剂
- [使用 Boltz-2 折叠蛋白质](https://modal.com/docs/examples/boltz_predict.md)：使用 SotA 开源模型根据序列预测分子结构和结合亲和力
- [构建蛋白质折叠仪表板](https://modal.com/docs/examples/esm3.md)：使用 ESM3、Molstar 和 Gradio 为蛋白质模型提供 Web UI
- [使用 Chai-1 折叠蛋白质](https://modal.com/docs/examples/chai1.md)：使用 SotA 开源模型根据序列预测分子结构