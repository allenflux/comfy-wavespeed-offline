# Comfy WaveSpeed · Node index

[Back to README](../README.en.md) · [简体中文](../docs-cn/nodes.md)

Nodes are grouped by ComfyUI menu. Select a node for its wiring diagram, parameters and outputs. Use the exact `class_type` in API workflows.

Solid lines indicate required inputs and outputs. Dashed lines indicate optional inputs. Diagrams show up to four ports per group. The tables list every port in order.

<a name="group-1"></a>

### wavespeed

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply First Block Cache](ports-01.md#node-1) | `ApplyFBCacheOnModel` | 6 / 0 | `MODEL` |
| [Compile Model+](ports-01.md#node-2) | `EnhancedCompileModel` | 10 / 0 | `*` |
| [Load Diffusion Model+](ports-01.md#node-3) | `EnhancedLoadDiffusionModel` | 2 / 0 | `MODEL` |

<a name="group-2"></a>

### wavespeed/velocator

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [🚀Compile Model](ports-01.md#node-4) | `VelocatorCompileModel` | 10 / 0 | `*` |
| [🚀Load &amp; Quantize CLIP](ports-01.md#node-5) | `VelocatorLoadAndQuantizeClip` | 13 / 0 | `CLIP` |
| [🚀Load &amp; Quantize Diffusion Model](ports-01.md#node-6) | `VelocatorLoadAndQuantizeDiffusionModel` | 10 / 0 | `MODEL` |
| [🚀Quantize Model](ports-01.md#node-7) | `VelocatorQuantizeModel` | 6 / 0 | `MODEL` |
