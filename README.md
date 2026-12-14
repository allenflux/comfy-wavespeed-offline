# Comfy WaveSpeed

为扩散模型提供首块缓存、编译和量化选项，并支持量化加载文本编码器。可固定种子和采样参数，分别比较开启缓存或编译后的耗时与画面细节。

[节点索引](#catalog)　·　[打包说明](PACKAGING.md)　·　[许可协议](LICENSE)　·　[原版说明](#original)

## 使用示例

```mermaid
flowchart LR
    A["载入扩散模型"] --> B["固定采样种子"] --> C["启用首块缓存"] --> D["对比耗时与细节"]
    style A fill:#e0f2fe,stroke:#0284c7,color:#0c4a6e
    style B fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style C fill:#ede9fe,stroke:#8b5cf6,color:#4c1d95
    style D fill:#ccfbf1,stroke:#0d9488,color:#134e4a
```

## 安装与定位

接口参考版本 **1.1.12**　·　**7** 个节点　·　部署基线 **Linux x86_64 / Python 3.12 / ComfyUI 0.48.1**

在已配置对应 Registry 的 ComfyUI 环境中，使用以下命令安装指定版本。`--no-deps` 会跳过依赖安装，运行时使用镜像和包内提供的依赖。

```bash
comfy node install comfy-wavespeed-offline@1.1.12 --mode local --no-deps --exit-on-fail
```

重启 ComfyUI 后，在画布上双击并搜索 **Apply First Block Cache**。导入 API 工作流时，用下表中的 `class_type` 核对节点标识。

<a name="catalog"></a>

## 节点索引

点击节点名查看接线图。蓝色表示必填项，橙色表示可选项，绿色表示输出。`COMBO` 表示下拉选择。端口较多时，图中每组展示前四项，完整顺序见图下方的表格。

| 节点接线图 | 工作流 class_type | 必填 / 可选 | 输出类型 |
|:---|:---|---:|:---|
| [Apply First Block Cache](docs-cn/ports-01.md#node-1) | `ApplyFBCacheOnModel` | 6 / 0 | `MODEL` |
| [Compile Model+](docs-cn/ports-01.md#node-2) | `EnhancedCompileModel` | 10 / 0 | `*` |
| [Load Diffusion Model+](docs-cn/ports-01.md#node-3) | `EnhancedLoadDiffusionModel` | 2 / 0 | `MODEL` |
| [🚀Compile Model](docs-cn/ports-01.md#node-4) | `VelocatorCompileModel` | 10 / 0 | `*` |
| [🚀Load &amp; Quantize CLIP](docs-cn/ports-01.md#node-5) | `VelocatorLoadAndQuantizeClip` | 13 / 0 | `CLIP` |
| [🚀Load &amp; Quantize Diffusion Model](docs-cn/ports-01.md#node-6) | `VelocatorLoadAndQuantizeDiffusionModel` | 10 / 0 | `MODEL` |
| [🚀Quantize Model](docs-cn/ports-01.md#node-7) | `VelocatorQuantizeModel` | 6 / 0 | `MODEL` |

<a name="original"></a>

## 原版说明

<details>
<summary>展开查看原有文档、来源与版本说明</summary>

# comfy-wavespeed-offline

Offline-ready, memory-guarded repackaging of [Comfy-WaveSpeed](https://github.com/chengzeyi/Comfy-WaveSpeed) (`unknown`) for air-gapped ComfyUI deployments and memory-bounded containers.

## Offline & Stability Hardening

- **Preflight RAM/VRAM OOM protection (`_offline_memory.py`)**: Guards large (`>= 64 MiB`) tensor allocations, concatenations, upscales, and batch repeats inside ComfyUI node classes (`0` guarded call sites) via ComfyUI's `comfy.memory_management.check_cpu_allocation` (with cgroup v2/v1 fallback) and GPU free VRAM budget.
- **Zero startup/runtime pip installs**: Removed `install.py` / `requirements.txt` (`dependencies = []` in `pyproject.toml`) and neutralized `0` runtime pip call(s).
- **Offline-first model loading**: Enforced signature-safe `local_files_only=True` on `0` HuggingFace loader/download call(s) (overridable with `COMFYUI_OFFLINE_ALLOW_DOWNLOAD=1`).
- **CPU-only & headless safety**: Guarded `1` `torch.cuda.empty_cache()` call(s) and `0` top-level `PromptServer.instance` reference(s).
- **Local static assets**: all local / no remote runtime assets; stripped `0` remote `<img>` tag(s) from node descriptions.
- **Built-in offline fallbacks**: none required.


</details>
