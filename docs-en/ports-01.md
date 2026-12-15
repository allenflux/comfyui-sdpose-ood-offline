# SDPose OOD · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Load GroundingDINO Model (SDPose)](#node-1) | `GroundingDinoModelLoader_SDPose` | 1 / 0 | `GROUNDING_DINO_MODEL` |
| [Load SDPose Model](#node-2) | `SDPoseOODLoader` | 4 / 0 | `SDPOSE_MODEL` |
| [Load YOLO Model](#node-3) | `YOLOModelLoader` | 1 / 0 | `YOLO_MODEL` |
| [Run SDPose Estimation](#node-4) | `SDPoseOODProcessor` | 5 / 13 | `IMAGE` · `POSE_KEYPOINT` |

<a name="node-1"></a>

### Load GroundingDINO Model (SDPose)

Workflow ID `GroundingDinoModelLoader_SDPose` · Menu `SDPose`

![Load GroundingDINO Model (SDPose) · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `GROUNDING_DINO_MODEL` | `GROUNDING_DINO_MODEL` | — |

<a name="node-2"></a>

### Load SDPose Model

Workflow ID `SDPoseOODLoader` · Menu `SDPose`

![Load SDPose Model · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_type` | `COMBO` | Dropdown |
| Required | `unet_precision` | `COMBO` | Dropdown |
| Required | `device` | `COMBO` | `auto` / `cuda` / `cpu` |
| Required | `unload_on_finish` | `BOOLEAN` | Boolean |
| Output 1 | `SDPOSE_MODEL` | `SDPOSE_MODEL` | — |

<a name="node-3"></a>

### Load YOLO Model

Workflow ID `YOLOModelLoader` · Menu `SDPose`

![Load YOLO Model · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model_name` | `COMBO` | Dropdown |
| Output 1 | `YOLO_MODEL` | `YOLO_MODEL` | — |

<a name="node-4"></a>

### Run SDPose Estimation

Workflow ID `SDPoseOODProcessor` · Menu `SDPose`

![Run SDPose Estimation · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `sdpose_model` | `SDPOSE_MODEL` | — |
| Required | `images` | `IMAGE` | Image batch |
| Required | `score_threshold` | `FLOAT` | 0.1 to 0.9 |
| Required | `overlay_alpha` | `FLOAT` | 0.0 to 1.0 |
| Required | `batch_size` | `INT` | 1 to 64 |
| Optional | `data_from_florence2` | `JSON` | — |
| Optional | `grounding_dino_model` | `GROUNDING_DINO_MODEL` | — |
| Optional | `prompt` | `STRING` | Text |
| Optional | `gd_threshold` | `FLOAT` | 0 to 1.0 |
| Optional | `yolo_model` | `YOLO_MODEL` | — |
| Optional | `save_for_editor` | `BOOLEAN` | Boolean |
| Optional | `filename_prefix_edit` | `STRING` | Text |
| Optional | `keep_face` | `BOOLEAN` | Boolean |
| Optional | `keep_hands` | `BOOLEAN` | Boolean |
| Optional | `keep_feet` | `BOOLEAN` | Boolean |
| Optional | `scale_for_xinsr` | `BOOLEAN` | Boolean |
| Optional | `pose_scale_factor` | `FLOAT` | 0.1 to 10.0 |
| Optional | `enable_confidence_filter` | `BOOLEAN` | Boolean |
| Output 1 | `images` | `IMAGE` | Image batch |
| Output 2 | `pose_keypoint` | `POSE_KEYPOINT` | — |

[Node index](nodes.md)
