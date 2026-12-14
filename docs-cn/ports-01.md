# Comfy-WaveSpeed · 接线图册

[返回节点索引](../README.md#catalog)

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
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

工作流标识 `ApplyFBCacheOnModel`　·　菜单 `wavespeed`

```mermaid
flowchart LR
    N["Apply First Block Cache"]
    A["model · MODEL<br/>object_to_patch · STRING<br/>residual_diff_threshold · FLOAT<br/>start · FLOAT<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `object_to_patch` | `STRING` | 文本 |
| 必填 | `residual_diff_threshold` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `start` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `end` | `FLOAT` | 0.0 ～ 1.0 |
| 必填 | `max_consecutive_cache_hits` | `INT` | 整数 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-2"></a>

### Compile Model+

工作流标识 `EnhancedCompileModel`　·　菜单 `wavespeed`

```mermaid
flowchart LR
    N["Compile Model+"]
    A["model · *<br/>is_patcher · BOOLEAN<br/>object_to_patch · STRING<br/>compiler · STRING<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["*"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `*` | 通配类型 |
| 必填 | `is_patcher` | `BOOLEAN` | 布尔值 |
| 必填 | `object_to_patch` | `STRING` | 文本 |
| 必填 | `compiler` | `STRING` | 文本 |
| 必填 | `fullgraph` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamic` | `BOOLEAN` | 布尔值 |
| 必填 | `mode` | `STRING` | 文本 |
| 必填 | `options` | `STRING` | 文本 |
| 必填 | `disable` | `BOOLEAN` | 布尔值 |
| 必填 | `backend` | `STRING` | 文本 |
| 输出 1 | `*` | `*` | 通配类型 |

<a name="node-3"></a>

### Load Diffusion Model+

工作流标识 `EnhancedLoadDiffusionModel`　·　菜单 `wavespeed`

```mermaid
flowchart LR
    N["Load Diffusion Model+"]
    A["unet_name · COMBO<br/>weight_dtype · COMBO"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `COMBO` | 下拉选项 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-4"></a>

### 🚀Compile Model

工作流标识 `VelocatorCompileModel`　·　菜单 `wavespeed/velocator`

```mermaid
flowchart LR
    N["Compile Model"]
    A["model · *<br/>is_patcher · BOOLEAN<br/>object_to_patch · STRING<br/>memory_format · COMBO<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["*"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `*` | 通配类型 |
| 必填 | `is_patcher` | `BOOLEAN` | 布尔值 |
| 必填 | `object_to_patch` | `STRING` | 文本 |
| 必填 | `memory_format` | `COMBO` | 下拉选项 |
| 必填 | `fullgraph` | `BOOLEAN` | 布尔值 |
| 必填 | `dynamic` | `BOOLEAN` | 布尔值 |
| 必填 | `mode` | `STRING` | 文本 |
| 必填 | `options` | `STRING` | 文本 |
| 必填 | `disable` | `BOOLEAN` | 布尔值 |
| 必填 | `backend` | `STRING` | 文本 |
| 输出 1 | `*` | `*` | 通配类型 |

<a name="node-5"></a>

### 🚀Load &amp; Quantize CLIP

工作流标识 `VelocatorLoadAndQuantizeClip`　·　菜单 `wavespeed/velocator`

```mermaid
flowchart LR
    N["Load   Quantize CLIP"]
    A["clip_name1 · COMBO<br/>clip_name2 · COMBO<br/>clip_name3 · COMBO<br/>type · COMBO<br/>另有 9 项"] -->|必填| N
    N -->|输出| Z["CLIP"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `clip_name1` | `COMBO` | 下拉选项 |
| 必填 | `clip_name2` | `COMBO` | 下拉选项 |
| 必填 | `clip_name3` | `COMBO` | 下拉选项 |
| 必填 | `type` | `COMBO` | 下拉选项 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 必填 | `lowvram` | `BOOLEAN` | 布尔值 |
| 必填 | `full_load` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize_on_load_device` | `BOOLEAN` | 布尔值 |
| 必填 | `quant_type` | `COMBO` | 下拉选项 |
| 必填 | `filter_fn` | `STRING` | 文本 |
| 必填 | `filter_fn_kwargs` | `STRING` | 文本 |
| 必填 | `kwargs` | `STRING` | 文本 |
| 输出 1 | `CLIP` | `CLIP` | 文本编码器 |

<a name="node-6"></a>

### 🚀Load &amp; Quantize Diffusion Model

工作流标识 `VelocatorLoadAndQuantizeDiffusionModel`　·　菜单 `wavespeed/velocator`

```mermaid
flowchart LR
    N["Load   Quantize Diffusion Model"]
    A["unet_name · COMBO<br/>weight_dtype · COMBO<br/>lowvram · BOOLEAN<br/>full_load · BOOLEAN<br/>另有 6 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `unet_name` | `COMBO` | 下拉选项 |
| 必填 | `weight_dtype` | `COMBO` | 下拉选项 |
| 必填 | `lowvram` | `BOOLEAN` | 布尔值 |
| 必填 | `full_load` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize` | `BOOLEAN` | 布尔值 |
| 必填 | `quantize_on_load_device` | `BOOLEAN` | 布尔值 |
| 必填 | `quant_type` | `COMBO` | 下拉选项 |
| 必填 | `filter_fn` | `STRING` | 文本 |
| 必填 | `filter_fn_kwargs` | `STRING` | 文本 |
| 必填 | `kwargs` | `STRING` | 文本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

<a name="node-7"></a>

### 🚀Quantize Model

工作流标识 `VelocatorQuantizeModel`　·　菜单 `wavespeed/velocator`

```mermaid
flowchart LR
    N["Quantize Model"]
    A["model · MODEL<br/>object_to_patch · STRING<br/>quant_type · COMBO<br/>filter_fn · STRING<br/>另有 2 项"] -->|必填| N
    N -->|输出| Z["MODEL"]
    style N fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style Z fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

| 方向 | 端口或参数 | 数据类型 | 说明或取值 |
|:---|:---|:---|:---|
| 必填 | `model` | `MODEL` | 扩散模型 |
| 必填 | `object_to_patch` | `STRING` | 文本 |
| 必填 | `quant_type` | `COMBO` | 下拉选项 |
| 必填 | `filter_fn` | `STRING` | 文本 |
| 必填 | `filter_fn_kwargs` | `STRING` | 文本 |
| 必填 | `kwargs` | `STRING` | 文本 |
| 输出 1 | `MODEL` | `MODEL` | 扩散模型 |

[返回节点索引](../README.md#catalog)
