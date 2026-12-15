# SDPose OOD

[简体中文](README.md) · English

## About

Extract pose keypoints and previews from image batches with SDPose OOD. Choose a person detector and select which body details to retain.

**Features**

- Locate people with YOLO or Grounding DINO
- Filter keypoints by confidence and toggle face, hand, and foot details
- Adjust overlay opacity and export pose keypoints

<details>
<summary>Supported options for common parameters</summary>

- [Load SDPose Model](docs-en/ports-01.md#node-2) · `unet_precision`  
  `fp32` · `fp16` · `bf16`

</details>

<a name="catalog"></a>

[Browse all 4 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Extract body keypoints and preview poses</summary>

Nodes · [Load SDPose Model](docs-en/ports-01.md#node-2) · [Load YOLO Model](docs-en/ports-01.md#node-3) · [Run SDPose Estimation](docs-en/ports-01.md#node-4)

![Extract body keypoints and preview poses (Chinese diagram)](docs-cn/art/workflow.svg)

![Load SDPose Model wiring diagram](docs-cn/art/node-002.svg)

</details>

<details>
<summary>Detect whole-body poses and preview the skeleton</summary>

![Detect whole-body poses and preview the skeleton](example.png)

</details>

## ComfyUI workflow

Start with [Load SDPose Model](docs-en/ports-01.md#node-2).

1. Load a batch of portraits.
2. Choose a detector to locate people.
3. Set the keypoint threshold.
4. Export pose previews and keypoints.

[Detect whole-body poses and preview the skeleton · JSON](workflow/sdpose_ood.json)

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfyui-sdpose-ood-offline@1.0.5 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Run SDPose Estimation`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
