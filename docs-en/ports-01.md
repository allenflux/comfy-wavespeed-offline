# Comfy WaveSpeed · Node reference

[Node index](nodes.md)

| Node | Workflow ID (class_type) | Required / optional | Outputs |
|:---|:---|---:|:---|
| [Apply First Block Cache](#node-1) | `ApplyFBCacheOnModel` | 6 / 0 | `MODEL` |
| [Compile Model+](#node-2) | `EnhancedCompileModel` | 10 / 0 | `*` |
| [Load Diffusion Model+](#node-3) | `EnhancedLoadDiffusionModel` | 2 / 0 | `MODEL` |
| [🚀Compile Model](#node-4) | `VelocatorCompileModel` | 10 / 0 | `*` |
| [🚀Load &amp; Quantize CLIP](#node-5) | `VelocatorLoadAndQuantizeClip` | 13 / 0 | `CLIP` |
| [🚀Load &amp; Quantize Diffusion Model](#node-6) | `VelocatorLoadAndQuantizeDiffusionModel` | 10 / 0 | `MODEL` |
| [🚀Quantize Model](#node-7) | `VelocatorQuantizeModel` | 6 / 0 | `MODEL` |

<a name="node-1"></a>

### Apply First Block Cache

Workflow ID `ApplyFBCacheOnModel` · Menu `wavespeed`

![Apply First Block Cache · wiring diagram](../docs-cn/art/node-001.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `object_to_patch` | `STRING` | Text |
| Required | `residual_diff_threshold` | `FLOAT` | 0.0 to 1.0 |
| Required | `start` | `FLOAT` | 0.0 to 1.0 |
| Required | `end` | `FLOAT` | 0.0 to 1.0 |
| Required | `max_consecutive_cache_hits` | `INT` | Integer |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-2"></a>

### Compile Model+

Workflow ID `EnhancedCompileModel` · Menu `wavespeed`

![Compile Model+ · wiring diagram](../docs-cn/art/node-002.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `*` | Wildcard |
| Required | `is_patcher` | `BOOLEAN` | Boolean |
| Required | `object_to_patch` | `STRING` | Text |
| Required | `compiler` | `STRING` | Text |
| Required | `fullgraph` | `BOOLEAN` | Boolean |
| Required | `dynamic` | `BOOLEAN` | Boolean |
| Required | `mode` | `STRING` | Text |
| Required | `options` | `STRING` | Text |
| Required | `disable` | `BOOLEAN` | Boolean |
| Required | `backend` | `STRING` | Text |
| Output 1 | `*` | `*` | Wildcard |

<a name="node-3"></a>

### Load Diffusion Model+

Workflow ID `EnhancedLoadDiffusionModel` · Menu `wavespeed`

![Load Diffusion Model+ · wiring diagram](../docs-cn/art/node-003.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `COMBO` | Dropdown |
| Required | `weight_dtype` | `COMBO` | Dropdown |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-4"></a>

### 🚀Compile Model

Workflow ID `VelocatorCompileModel` · Menu `wavespeed/velocator`

![🚀Compile Model · wiring diagram](../docs-cn/art/node-004.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `*` | Wildcard |
| Required | `is_patcher` | `BOOLEAN` | Boolean |
| Required | `object_to_patch` | `STRING` | Text |
| Required | `memory_format` | `COMBO` | Dropdown |
| Required | `fullgraph` | `BOOLEAN` | Boolean |
| Required | `dynamic` | `BOOLEAN` | Boolean |
| Required | `mode` | `STRING` | Text |
| Required | `options` | `STRING` | Text |
| Required | `disable` | `BOOLEAN` | Boolean |
| Required | `backend` | `STRING` | Text |
| Output 1 | `*` | `*` | Wildcard |

<a name="node-5"></a>

### 🚀Load &amp; Quantize CLIP

Workflow ID `VelocatorLoadAndQuantizeClip` · Menu `wavespeed/velocator`

![🚀Load & Quantize CLIP · wiring diagram](../docs-cn/art/node-005.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `clip_name1` | `COMBO` | Dropdown |
| Required | `clip_name2` | `COMBO` | Dropdown |
| Required | `clip_name3` | `COMBO` | Dropdown |
| Required | `type` | `COMBO` | Dropdown |
| Required | `weight_dtype` | `COMBO` | Dropdown |
| Required | `lowvram` | `BOOLEAN` | Boolean |
| Required | `full_load` | `BOOLEAN` | Boolean |
| Required | `quantize` | `BOOLEAN` | Boolean |
| Required | `quantize_on_load_device` | `BOOLEAN` | Boolean |
| Required | `quant_type` | `COMBO` | Dropdown |
| Required | `filter_fn` | `STRING` | Text |
| Required | `filter_fn_kwargs` | `STRING` | Text |
| Required | `kwargs` | `STRING` | Text |
| Output 1 | `CLIP` | `CLIP` | Text encoder |

<a name="node-6"></a>

### 🚀Load &amp; Quantize Diffusion Model

Workflow ID `VelocatorLoadAndQuantizeDiffusionModel` · Menu `wavespeed/velocator`

![🚀Load & Quantize Diffusion Model · wiring diagram](../docs-cn/art/node-006.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `unet_name` | `COMBO` | Dropdown |
| Required | `weight_dtype` | `COMBO` | Dropdown |
| Required | `lowvram` | `BOOLEAN` | Boolean |
| Required | `full_load` | `BOOLEAN` | Boolean |
| Required | `quantize` | `BOOLEAN` | Boolean |
| Required | `quantize_on_load_device` | `BOOLEAN` | Boolean |
| Required | `quant_type` | `COMBO` | Dropdown |
| Required | `filter_fn` | `STRING` | Text |
| Required | `filter_fn_kwargs` | `STRING` | Text |
| Required | `kwargs` | `STRING` | Text |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

<a name="node-7"></a>

### 🚀Quantize Model

Workflow ID `VelocatorQuantizeModel` · Menu `wavespeed/velocator`

![🚀Quantize Model · wiring diagram](../docs-cn/art/node-007.svg)

| Direction | Port or parameter | Type | Values or description |
|:---|:---|:---|:---|
| Required | `model` | `MODEL` | Diffusion model |
| Required | `object_to_patch` | `STRING` | Text |
| Required | `quant_type` | `COMBO` | Dropdown |
| Required | `filter_fn` | `STRING` | Text |
| Required | `filter_fn_kwargs` | `STRING` | Text |
| Required | `kwargs` | `STRING` | Text |
| Output 1 | `MODEL` | `MODEL` | Diffusion model |

[Node index](nodes.md)
