# SDPose OOD

简体中文 · [English](README.en.md)

## 简介

从图像批次中提取人体姿态，输出关键点和可视化结果。

**主要功能**

- 可使用 YOLO 或 Grounding DINO 定位人物
- 按置信度筛选关键点，分别控制脸部、手部与足部细节
- 可调节姿态叠加透明度并导出关键点

<details>
<summary>常用参数的可选值</summary>

- [Load SDPose Model](docs-cn/ports-01.md#node-2) · `unet_precision`  
  `fp32` · `fp16` · `bf16`

</details>

<a name="catalog"></a>

[查看全部 4 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>提取人体关键点并预览姿态</summary>

相关节点　[Load SDPose Model](docs-cn/ports-01.md#node-2) · [Load YOLO Model](docs-cn/ports-01.md#node-3) · [Run SDPose Estimation](docs-cn/ports-01.md#node-4)

![提取人体关键点并预览姿态](docs-cn/art/workflow.svg)

![Load SDPose Model 接线图](docs-cn/art/node-002.svg)

</details>

<details>
<summary>检测全身姿态并预览骨架</summary>

![检测全身姿态并预览骨架](example.png)

</details>

## ComfyUI 工作流

在画布上添加 [Load SDPose Model](docs-cn/ports-01.md#node-2)。

先用检测模型定位画面中的人物，再设置关键点筛选阈值。对照姿态预览和原图，决定是否保留面部、手部与足部的细节。

[检测全身姿态并预览骨架 · JSON](workflow/sdpose_ood.json)

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfyui-sdpose-ood-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Run SDPose Estimation`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfyui-sdpose-ood-offline

Offline-ready, memory-guarded repackaging of [ComfyUI-SDPose-OOD](https://github.com/judian17/ComfyUI-SDPose-OOD.git) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`2` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `11` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
