# SDPose OOD · 接线图册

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

![Load GroundingDINO Model (SDPose) · 接线图](art/node-001.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `GROUNDING_DINO_MODEL` | `GROUNDING_DINO_MODEL` | — |

<a name="node-2"></a>

### Load SDPose Model

工作流标识 `SDPoseOODLoader`　·　菜单 `SDPose`

![Load SDPose Model · 接线图](art/node-002.svg)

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

![Load YOLO Model · 接线图](art/node-003.svg)

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model_name` | `COMBO` | 下拉选项 |
| 输出 1 | `YOLO_MODEL` | `YOLO_MODEL` | — |

<a name="node-4"></a>

### Run SDPose Estimation

工作流标识 `SDPoseOODProcessor`　·　菜单 `SDPose`

![Run SDPose Estimation · 接线图](art/node-004.svg)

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
