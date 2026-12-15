# Comfy WaveSpeed

简体中文 · [English](README.en.md)

## 简介

为扩散模型提供首块缓存、编译和量化选项，并支持量化加载文本编码器。

**主要功能**

- 按残差阈值控制首块缓存复用
- 限定缓存生效区间与连续命中次数
- 支持模型编译及文本编码器量化

<details>
<summary>常用参数的可选值</summary>

- [Load Diffusion Model+](docs-cn/ports-01.md#node-3) · `weight_dtype`  
  `default` · `float32` · `float64` · `bfloat16` · `float16` · `fp8_e4m3fn` · `fp8_e4m3fn_fast` · `fp8_e5m2`

</details>

<a name="catalog"></a>

[查看全部 7 个节点及接线图](docs-cn/nodes.md)

## 示例

<details>
<summary>对比首块缓存的耗时与画质</summary>

相关节点　[Load Diffusion Model+](docs-cn/ports-01.md#node-3) · [Apply First Block Cache](docs-cn/ports-01.md#node-1)

![对比首块缓存的耗时与画质](docs-cn/art/workflow.svg)

![Load Diffusion Model+ 接线图](docs-cn/art/node-003.svg)

</details>

<details>
<summary>为扩散模型启用首块缓存</summary>

![为扩散模型启用首块缓存](assets/usage_fbcache.png)

</details>

<details>
<summary>串联缓存与模型编译</summary>

![串联缓存与模型编译](assets/usage_compile.png)

</details>

## ComfyUI 工作流

在画布上添加 [Load Diffusion Model+](docs-cn/ports-01.md#node-3)。

先固定提示词、种子和采样参数，记录一次生成耗时，再开启首块缓存。对照两次输出的纹理和边缘，判断是否适合当前模型。

<a name="install"></a>

## 安装

先安装 [ComfyUI](https://github.com/Comfy-Org/ComfyUI) 和 `comfy-cli`，将 CLI 指向提供此版本的 Registry。

```bash
comfy node install comfy-wavespeed-offline@1.1.12 --mode local --no-deps --exit-on-fail
```

`--no-deps` 会跳过依赖安装，运行时使用镜像和包中已有的依赖。重启 ComfyUI 后，双击画布搜索 `Apply First Block Cache`。

参考环境为 Linux x86_64、Python 3.12 和 ComfyUI 0.48.1。

---

[打包说明](PACKAGING.md) · [许可协议](LICENSE)

<a name="original"></a>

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
