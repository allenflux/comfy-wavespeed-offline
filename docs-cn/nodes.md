# Comfy WaveSpeed · 节点索引

[返回项目首页](../README.md) · [English](../docs-en/nodes.md)

按 ComfyUI 菜单分组。点击节点名查看接线图、参数和输出。导入 API 工作流时请使用 `class_type` 列中的标识。

接线图用实线表示必填输入和输出，虚线表示可选输入。每组最多画出四个端口，完整顺序见图下方的表格。

<a name="group-1"></a>

### wavespeed

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply First Block Cache](ports-01.md#node-1) | `ApplyFBCacheOnModel` | 6 / 0 | `MODEL` |
| [Compile Model+](ports-01.md#node-2) | `EnhancedCompileModel` | 10 / 0 | `*` |
| [Load Diffusion Model+](ports-01.md#node-3) | `EnhancedLoadDiffusionModel` | 2 / 0 | `MODEL` |

<a name="group-2"></a>

### wavespeed/velocator

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [🚀Compile Model](ports-01.md#node-4) | `VelocatorCompileModel` | 10 / 0 | `*` |
| [🚀Load &amp; Quantize CLIP](ports-01.md#node-5) | `VelocatorLoadAndQuantizeClip` | 13 / 0 | `CLIP` |
| [🚀Load &amp; Quantize Diffusion Model](ports-01.md#node-6) | `VelocatorLoadAndQuantizeDiffusionModel` | 10 / 0 | `MODEL` |
| [🚀Quantize Model](ports-01.md#node-7) | `VelocatorQuantizeModel` | 6 / 0 | `MODEL` |
