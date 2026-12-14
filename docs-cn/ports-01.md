# ComfyUI-SDPose-OOD · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Load GroundingDINO Model (SDPose)](#node-1) | `GroundingDinoModelLoader_SDPose` | 1 / 0 | `GROUNDING_DINO_MODEL` |
| [Load SDPose Model](#node-2) | `SDPoseOODLoader` | 4 / 0 | `SDPOSE_MODEL` |
| [Load YOLO Model](#node-3) | `YOLOModelLoader` | 1 / 0 | `YOLO_MODEL` |
| [Run SDPose Estimation](#node-4) | `SDPoseOODProcessor` | 5 / 13 | `IMAGE` · `POSE_KEYPOINT` |

<a name="node-1"></a>

### Load GroundingDINO Model (SDPose)

工作流标识 `GroundingDinoModelLoader_SDPose`　·　菜单 `SDPose`

```mermaid
flowchart LR
    N["Load GroundingDINO Model (SDPose)"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["GROUNDING_DINO_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `GROUNDING_DINO_MODEL` | `GROUNDING_DINO_MODEL` | — |

<a name="node-2"></a>

### Load SDPose Model

工作流标识 `SDPoseOODLoader`　·　菜单 `SDPose`

```mermaid
flowchart LR
    N["Load SDPose Model"]
    A["model_type · COMBO<br/>unet_precision · COMBO<br/>device · COMBO<br/>unload_on_finish · BOOLEAN"] -->|必填| N
    N -->|输出| Z["SDPOSE_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_type` | `COMBO` | 下拉选项 |
| 必填 | `unet_precision` | `COMBO` | 下拉选项 |
| 必填 | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| 必填 | `unload_on_finish` | `BOOLEAN` | 布尔值 |
| 输出 1 | `SDPOSE_MODEL` | `SDPOSE_MODEL` | — |

<a name="node-3"></a>

### Load YOLO Model

工作流标识 `YOLOModelLoader`　·　菜单 `SDPose`

```mermaid
flowchart LR
    N["Load YOLO Model"]
    A["model_name · COMBO"] -->|必填| N
    N -->|输出| Z["YOLO_MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `YOLO_MODEL` | `YOLO_MODEL` | — |

<a name="node-4"></a>

### Run SDPose Estimation

工作流标识 `SDPoseOODProcessor`　·　菜单 `SDPose`

```mermaid
flowchart LR
    N["Run SDPose Estimation"]
    A["sdpose_model · SDPOSE_MODEL<br/>images · IMAGE<br/>score_threshold · FLOAT<br/>overlay_alpha · FLOAT<br/>另有 1 项"] -->|必填| N
    B["data_from_florence2 · JSON<br/>grounding_dino_model · GROUNDING_DINO_MODEL<br/>prompt · STRING<br/>gd_threshold · FLOAT<br/>另有 9 项"] -->|可选| N
    N -->|输出| Z["images · IMAGE<br/>pose_keypoint · POSE_KEYPOINT"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#fef3c7,stroke:#d97706,color:#78350f
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `sdpose_model` | `SDPOSE_MODEL` | — |
| 必填 | `images` | `IMAGE` | 图像批次 |
| 必填 | `score_threshold` | `FLOAT` | 0.1 ～ 0.9 |
| 必填 | `overlay_alpha` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `batch_size` | `INT` | 1 ～ 64 |
| 可选 | `data_from_florence2` | `JSON` | — |
| 可选 | `grounding_dino_model` | `GROUNDING_DINO_MODEL` | — |
| 可选 | `prompt` | `STRING` | 文本 |
| 可选 | `gd_threshold` | `FLOAT` | 0 ～ 1.0 |
| 可选 | `yolo_model` | `YOLO_MODEL` | — |
| 可选 | `save_for_editor` | `BOOLEAN` | 布尔值 |
| 可选 | `filename_prefix_edit` | `STRING` | 文本 |
| 可选 | `keep_face` | `BOOLEAN` | 布尔值 |
| 可选 | `keep_hands` | `BOOLEAN` | 布尔值 |
| 可选 | `keep_feet` | `BOOLEAN` | 布尔值 |
| 可选 | `scale_for_xinsr` | `BOOLEAN` | 布尔值 |
| 可选 | `pose_scale_factor` | `FLOAT` | 0.1 ～ 10.0 |
| 可选 | `enable_confidence_filter` | `BOOLEAN` | 布尔值 |
| 输出 1 | `images` | `IMAGE` | 图像批次 |
| 输出 2 | `pose_keypoint` | `POSE_KEYPOINT` | — |

[返回节点索引](../README.md#catalog)
