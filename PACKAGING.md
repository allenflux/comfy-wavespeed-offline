# Packaging & Hardening Summary — `comfy-wavespeed-offline`

| Field | Value |
| --- | --- |
| Package Name | `comfy-wavespeed-offline` |
| Version | `1.1.9` |
| PublisherId | `thirdparty` |
| Upstream Source | `https://github.com/chengzeyi/Comfy-WaveSpeed` (`unknown`) |
| Python Files Modified | `1` / `7` |
| OOM Preflight Call Sites Guarded | `0` |
| HuggingFace Calls Hardened (`local_files_only=True`) | `0` |
| Runtime `pip` Calls Neutralized | `0` |
| `torch.cuda.empty_cache()` Guarded | `1` |
| Top-Level `PromptServer.instance` Guarded | `0` |
| Remote Web Assets Localized | `all local / no remote runtime assets` |
| Built-in Offline Fallbacks | `none required` |
| Non-Runtime Bloat / Cache Files Stripped | `0` |
| Syntax Check (`compile` all `.py`) | **PASS** (`0` compiled, `0` pre-existing upstream non-Py3 skipped) |
| Public Safety Scan | **PASS** (0 internal paths/domains/tokens) |
| Live ComfyUI Acceptance | Deferred to batch real-GPU-host verification |
