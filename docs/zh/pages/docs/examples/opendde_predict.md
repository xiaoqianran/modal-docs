<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用 OpenDDE v2 共同折叠并设计新的生物制剂

[OpenDDE v2](https://huggingface.co/aurekaresearch/OpenDDE) 是一个开源的，
用于全原子结构预测的1B参数生物分子基础模型，
约束条件共同折叠和*从头*活页夹设计。

在这里，我们在单个 GPU 上运行 OpenDDE v2 来预测
短肽和乙酸根离子。

运行示例：

```bash
modal run --detach opendde_predict.py
```

预测保存到 `opendde-results` [模态音量](https://modal.com/docs/guide/volumes)
在`<call-id>/peptide-acetate/seed_101/predictions/peptide-acetate_sample_0.cif`下。
在 [Molstar Viewer](https://molstar.org/viewer) 中打开 `.cif` 文件即可查看这两个分子。

```python
import json
import shlex
import subprocess
from pathlib import Path

import modal

```

## 缓存 OpenDDE v2 检查点我们使用官方 OpenDDE v2 映像并将检查点缓存在
第一次运行时的模态音量。

```python
OPENDDE_ROOT_DIR = "/opendde_data"
CHECKPOINT_REVISION = "e37b53cd1a703bb96a51daa48981126721768369"
RESULTS_DIR = Path("/results")

app = modal.App(name="example-opendde-predict")
weights_volume = modal.Volume.from_name("opendde-weights", create_if_missing=True)
results_volume = modal.Volume.from_name("opendde-results", create_if_missing=True)

image = modal.Image.from_registry(
    "aurekaresearch/opendde:v2@sha256:3d283d2cbbef944fe4c428a3ab43f980a5cad03b5cdffcd359c39bdbbfeaafcc"
).env({"OPENDDE_ROOT_DIR": OPENDDE_ROOT_DIR})


def download_checkpoint() -> str:
    from huggingface_hub import hf_hub_download

    checkpoint = hf_hub_download(
        repo_id="aurekaresearch/OpenDDE",
        filename="checkpoints/v2/opendde_v2_co.pt",
        revision=CHECKPOINT_REVISION,
        local_dir=OPENDDE_ROOT_DIR,
    )
    weights_volume.commit()
    return checkpoint


```

## 在 GPU 上运行联合折叠

每个函数调用都会写入结果卷上其自己的目录。开放式DDE
使用每个作业的 `modelSeeds` 并为每个种子写入一个结构。

```python
@app.function(
    image=image,
    gpu="H100",
    volumes={OPENDDE_ROOT_DIR: weights_volume, RESULTS_DIR: results_volume},
    timeout=4 * 60 * 60,
)
def predict(jobs: list[dict]) -> None:
    call_id = modal.current_function_call_id()
    assert call_id is not None
    run_dir = RESULTS_DIR / call_id
    run_dir.mkdir(exist_ok=True)

    checkpoint = download_checkpoint()
    job_file = run_dir / "jobs.json"
    job_file.write_text(json.dumps(jobs))
    cmd = [
        "opendde",
        "pred",
        f"--input={job_file}",
        f"--out_dir={run_dir}",
        f"--load_checkpoint_path={checkpoint}",
        "--dtype=bf16",
        "--sample=1",
        "--use_msa=false",
    ]
    print(shlex.join(cmd), flush=True)
    result = subprocess.run(cmd)

    results_volume.commit()
    result.check_returncode()


SAMPLE_JOB = {
    "name": "peptide-acetate",
    "modelSeeds": [101],
    "sequences": [
        {"proteinChain": {"sequence": "ACDEFGHIK", "count": 1}},
        {"ligand": {"ligand": "CCD_ACT", "count": 1}},
    ],
}


@app.local_entrypoint()
def main(input: str | None = None):
    jobs = json.loads(Path(input).read_text()) if input is not None else [SAMPLE_JOB]
    call = predict.spawn(jobs)
    print(
        f"results Volume directory: {results_volume.name}/{call.object_id}", flush=True
    )
    call.get()


```

## 预测抗体环的骨架

OpenDDE 还可以预测单域抗体中 CDR-H3 环的形状
（VHH）。在[输入JSON](https://github.com/modal-labs/modal-examples/blob/main/06_gpu_and_ml/protein-folding/data/opendde_7st3_vhh_h3_design.json)中，
B 链上的 10 个 `X` 残基标记了环。其余抗体
顺序是固定的。 `distance_constraint.site`场引导链B走向
抗原（A 链）上的残基 69 和 72 以 8 Å 距离结合。

尝试一下：
```bash
modal run --detach opendde_predict.py --input data/opendde_7st3_vhh_h3_design.json
```

开放`<call-id>/7st3_vhh_h3_design/seed_101/predictions/7st3_vhh_h3_design_sample_0.cif`
来自[Molstar Viewer](https://molstar.org/viewer)中的`opendde-results`卷。
在链 B 上，残基 96-105 被标记为 `UNK` 并包含预测的主链原子。

## 参考文献

更多高级 OpenDDE 示例请参见【骨干设计教程】(https://github.com/aurekaresearch/OpenDDE/blob/main/docs/design.md)。
要配置 OpenDDE 运行器，请参阅[推理指南](https://github.com/aurekaresearch/OpenDDE/blob/main/docs/inference_instructions.md)。