# Comfy WaveSpeed

[简体中文](README.md) · English

## About

Apply first-block caching, compilation or quantization to diffusion models and load quantized text encoders.

**Features**

- Set a residual threshold for first-block cache reuse
- Limit the cache window and consecutive hits
- Compile models and quantize text encoders

<details>
<summary>Supported options for common parameters</summary>

- [Load Diffusion Model+](docs-en/ports-01.md#node-3) · `weight_dtype`  
  `default` · `float32` · `float64` · `bfloat16` · `float16` · `fp8_e4m3fn` · `fp8_e4m3fn_fast` · `fp8_e5m2`

</details>

<a name="catalog"></a>

[Browse all 7 nodes and wiring diagrams](docs-en/nodes.md)

## Examples

<details>
<summary>Compare speed and detail with first-block caching</summary>

Nodes · [Load Diffusion Model+](docs-en/ports-01.md#node-3) · [Apply First Block Cache](docs-en/ports-01.md#node-1)

![Compare speed and detail with first-block caching (Chinese diagram)](docs-cn/art/workflow.svg)

![Load Diffusion Model+ wiring diagram](docs-cn/art/node-003.svg)

</details>

<details>
<summary>Enable first-block caching on a diffusion model</summary>

![Enable first-block caching on a diffusion model](assets/usage_fbcache.png)

</details>

<details>
<summary>Combine caching with model compilation</summary>

![Combine caching with model compilation](assets/usage_compile.png)

</details>

## ComfyUI workflow

Start with [Load Diffusion Model+](docs-en/ports-01.md#node-3).

1. Load a diffusion model.
2. Fix the sampling seed.
3. Enable first-block caching.
4. Compare runtime and image detail.

<a name="install"></a>

## Installation

Install [ComfyUI](https://github.com/Comfy-Org/ComfyUI) and `comfy-cli`, then configure the CLI to use the registry that hosts this version.

```bash
comfy node install comfy-wavespeed-offline@1.1.12 --mode local --no-deps --exit-on-fail
```

`--no-deps` skips dependency installation. The package uses the libraries in the image and the bundle. Restart ComfyUI, double-click the canvas and search for `Apply First Block Cache`.

Reference environment · Linux x86_64 · Python 3.12 · ComfyUI 0.48.1

---

[Packaging](PACKAGING.md) · [License](LICENSE) · [Original documentation](README.md#original)
