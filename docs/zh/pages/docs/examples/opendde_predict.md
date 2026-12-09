<!-- modal-docs: machine-translated zh-CN from English source -->

# 使用 OpenDDE v2 共同折叠和设计新的生物制剂

在一台 H100 上使用 [OpenDDE v2](https://huggingface.co/aurekaresearch/OpenDDE)
预测短肽和乙酸根离子的联合结构。
从包含此脚本的目录运行示例。

```bash
modal run --detach opendde_predict.py
```

开放`output/peptide-acetate/seed_101/predictions/peptide-acetate_sample_0.cif`
在结构查看器中查看两个分子。它旁边的 JSON 文件包含
置信度摘要和原子级数据。通过`--input jobs.json`即可使用自己的工作和种子。

```python
import json
import shlex
import shutil
import subprocess
from pathlib import Path
from tempfile import NamedTemporaryFile, TemporaryDirectory
from unicodedata import normalize

import modal
from modal.types import FileEntryType

```

## 缓存 OpenDDE v2 检查点

官方 OpenDDE 2.0.0 映像包含 GPU 运行时。第一次通话
下载通用 v2 检查点 (2.04 GB) 并检查其 SHA-256
在将其发布到权重卷之前对照发布清单。
OpenDDE 将其参考数据缓存在同一卷上。的
[v2权重许可证](https://github.com/aurekaresearch/OpenDDE/blob/v2.0.0/LICENSE-OpenDDE-v2.md)
需要事先书面授权外部模型服务。

```python
HOURS = 60 * 60
OPENDDE_ROOT_DIR = "/opendde_data"
RESULTS_DIR = Path("/results")

app = modal.App(name="example-opendde-predict")
weights_volume = modal.Volume.from_name("opendde-weights", create_if_missing=True)
results_volume = modal.Volume.from_name("opendde-results", create_if_missing=True)

image = modal.Image.from_registry(
    "aurekaresearch/opendde:v2@sha256:3d283d2cbbef944fe4c428a3ab43f980a5cad03b5cdffcd359c39bdbbfeaafcc"
).env({"OPENDDE_ROOT_DIR": OPENDDE_ROOT_DIR})


def cache_v2_checkpoint():
    from opendde.config.model_manifest import checkpoint_url, verify_checkpoint_file
    from opendde.utils.download import download_from_url

    checkpoint = Path(OPENDDE_ROOT_DIR) / "checkpoint" / "opendde_v2.pt"
    if checkpoint.is_file():
        return

    checkpoint.parent.mkdir(parents=True, exist_ok=True)
    with TemporaryDirectory(dir=checkpoint.parent) as staging_dir:
        staged = Path(staging_dir) / checkpoint.name
        download_from_url(checkpoint_url(checkpoint.name), str(staged))
        verify_checkpoint_file(staged)
        staged.replace(checkpoint)
    weights_volume.commit()


```

## 在 GPU 上运行联合折叠

每个函数调用都会写入结果卷上其自己的目录。开放式DDE
使用每个作业的 `modelSeeds` 并为每个种子写入一个结构。 MSA 查找是
禁用，因此输入序列远离公共 ColabFold MSA 服务器。

```python
@app.function(
    image=image,
    gpu="H100",
    volumes={OPENDDE_ROOT_DIR: weights_volume, RESULTS_DIR: results_volume},
    timeout=4 * HOURS,
)
def predict(jobs: list[dict], full_data: bool = True) -> None:
    call_id = modal.current_function_call_id()
    assert call_id is not None
    run_dir = RESULTS_DIR / call_id
    run_dir.mkdir(exist_ok=True)

    cache_v2_checkpoint()
    # OpenDDE also writes a preprocessed copy of the input under its output directory.
    # Keep that workspace on the container and publish just predictions and errors.
    with TemporaryDirectory() as scratch:
        job_file = Path(scratch) / "jobs.json"
        job_file.write_text(json.dumps(jobs))
        output = Path(scratch) / "out"
        cmd = [
            "opendde",
            "pred",
            f"--input={job_file}",
            f"--out_dir={output}",
            "--model_name=opendde_v2",
            "--dtype=bf16",
            f"--need_atom_confidence={str(full_data).lower()}",
            "--sample=1",
            "--use_msa=false",
            "--use_tfg_guidance=false",
        ]
        print(shlex.join(cmd), flush=True)
        result = subprocess.run(cmd)
        for folder in output.glob("*/seed_*/predictions"):
            shutil.copytree(
                folder, run_dir / folder.relative_to(output), dirs_exist_ok=True
            )
        if (output / "ERR").is_dir():
            shutil.copytree(output / "ERR", run_dir / "ERR", dirs_exist_ok=True)

    results_volume.commit()
    result.check_returncode()


```

## 下载结果

入口点生成函数，等待它，并复制运行的文件
从卷到`--out-dir`（默认`./output`）。通过`--no-full-data`
跳过较大的原子级置信度文件。

每次运行在 `opendde-results` 卷上都有自己的 `fc-...` 目录。的
入口点在等待之前打印它，并且 `modal volume ls opendde-results`
将它们全部列出。使用`--detach`，即使本地客户端运行也能完成
退出，并且失败的 OpenDDE 进程仍然留下其预测和 `ERR/`
那里报道。使用以下命令获取或删除运行：

```bash
modal volume get opendde-results fc-XXXX .
modal volume rm -r opendde-results fc-XXXX
```

```python
SAMPLE_JOB = {
    "name": "peptide-acetate",
    "modelSeeds": [101],
    "sequences": [
        {"proteinChain": {"sequence": "ACDEFGHIK", "count": 1}},
        {"ligand": {"ligand": "CCD_ACT", "count": 1}},
    ],
}


@app.local_entrypoint()
def main(input: str | None = None, out_dir: str = "./output", full_data: bool = True):
    jobs = json.loads(Path(input).read_text()) if input is not None else [SAMPLE_JOB]

    # Check before starting the GPU so every job has a distinct local directory,
    # including on filesystems that ignore case or normalize Unicode.
    names = {}
    for job in jobs:
        name = job["name"]
        key = normalize("NFC", name.casefold())
        if key in names:
            raise ValueError(
                f"Choose distinct job names for {names[key]!r} and {name!r}."
            )
        names[key] = name

    call = predict.spawn(jobs, full_data)
    print(
        f"Results Volume directory: {results_volume.name}/{call.object_id}", flush=True
    )
    call.get()
    for entry in results_volume.iterdir(call.object_id, recursive=True):
        if entry.type != FileEntryType.FILE:
            continue
        relative = Path(entry.path).relative_to(call.object_id)
        path = Path(out_dir) / relative
        path.parent.mkdir(parents=True, exist_ok=True)
        # Stage a private file and publish it only after the download completes.
        with TemporaryDirectory(dir=path.parent) as staging_dir:
            with NamedTemporaryFile(dir=staging_dir, delete=False) as dest:
                dest.writelines(results_volume.read_file(entry.path))
            Path(dest.name).replace(path)
        print(path)


```

## 预测抗体环的骨架

OpenDDE 可以预测单域抗体中 CDR-H3 环的形状
（VHH）。在[输入JSON](https://github.com/modal-labs/modal-examples/blob/main/06_gpu_and_ml/protein-folding/data/opendde_7st3_vhh_h3_design.json)中，B 链上的 10 个 `X` 残基标记了环。其余抗体
顺序是固定的。 `distance_constraint.site`场引导链B走向
抗原（A 链）上的残基 69 和 72 以 8 Å 距离结合。

从包含此脚本的目录中，将 JSON 文件传递到 Modal
入口点。它将作业发送到 GPU 函数，该函数运行
`opendde pred --input` 并生成一个没有 MSA 的骨干样本。

```bash
modal run --detach opendde_predict.py --input data/opendde_7st3_vhh_h3_design.json
```

开放`output/7st3_vhh_h3_design/seed_101/predictions/7st3_vhh_h3_design_sample_0.cif`
在结构查看器中。在链 B 上，残基 96–105 被标记为`UNK`，并且
包含预测的骨架原子。

## 参考文献

更多高级 OpenDDE 示例请参见【骨干设计教程】(https://github.com/aurekaresearch/OpenDDE/blob/main/docs/design.md)。
要配置 OpenDDE 运行器，请参阅[推理指南](https://github.com/aurekaresearch/OpenDDE/blob/main/docs/inference_instructions.md)。