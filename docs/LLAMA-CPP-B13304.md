# llama.cpp b13304

Since 2026-12-15 the stack runs on llama.cpp **b13304** (Windows CUDA 12.4) instead of b10984. The chat page is
still the WebUI of b10984, which the launcher now serves from a folder. This note lists what changed and why.

## Why

Newer model families need newer builds: Qwen4-35B-A3B needs b12969 or newer, Inkling 2 Mini b12611 or newer.

## What changed

| File | Change |
|---|---|
| `start-qwen38.ps1` | `$LlamaDir` points at `C:\LLM\llama.cpp-b13304`. The router serves `llama.cpp-b13304\webui-b10984` with `--path` when that folder has an `index.html`. Built-in tools are turned on for the router only (see below) |
| `gpu_profile.py` | `LLAMA_SERVER` points at b13304 |
| `models-preset.user.example.ini` | `agent = off` under `[*]`, and tested presets for three new models |
| `tests/test_docs_semantic.py` | the live embedding test tries b13304 first |

The full local test suite (2,550 tests) passed on b13304.

## The WebUI stays at b10984

The WebUI inside b13304 upgrades the browser's chat database on first open, which is hard to undo, and lacks some
of the elements that `projects/static/webui-enhance.js` hooks into. So the launcher serves the b10984 WebUI from
`C:\LLM\llama.cpp-b13304\webui-b10984`. `dist.tar.gz` is the prebuilt WebUI that llama.cpp's own build downloads:

```powershell
$base = 'https://huggingface.co/buckets/ggml-org/llama-ui/resolve/b10984'
Invoke-WebRequest "$base/dist.tar.gz?download=true" -OutFile dist.tar.gz
Invoke-WebRequest "$base/dist.tar.gz.sha256?download=true" -OutFile dist.tar.gz.sha256
(Get-FileHash dist.tar.gz -Algorithm SHA256).Hash   # compare with dist.tar.gz.sha256
New-Item -ItemType Directory C:\LLM\llama.cpp-b13304\webui-b10984 | Out-Null
tar -xzf dist.tar.gz -C C:\LLM\llama.cpp-b13304\webui-b10984
```

Without the folder the launcher prints a yellow warning and the router serves its built-in WebUI.

The raw WebUI on the router port (`http://127.0.0.1:8099`) now shows a blank page instead of asking for the API
key. Use `http://127.0.0.1:<project port>/?ui=1` as before.

## Tokens and built-in tools

The router still requires the bearer token (401 without it). On b13304 the per-model processes that the router
starts do not check it; that is how this llama.cpp version works (b10984 answered 401). The router forwards its
own command line to those processes, so `--agent` on the router turned on the built-in tools (commands, file
reads, `/cors-proxy`) in every model process, where a local program that found the port could use them without
a token.

The launcher now:

- starts the router with `LLAMA_ARG_AGENT=1` in its environment instead of `--agent` when a preset is in use;
- relies on `agent = off` under `[*]` in `models-preset.user.ini` to keep the tools off in the model processes
  (the preset wins over the inherited variable), and prints a yellow warning if that line is missing;
- restarts a router that still runs the old way (`--agent` together with `--models-preset`);
- keeps `-Agent:$false`, which turns the built-in tools off everywhere.

The fallback mode without a preset still passes `--agent`, so the gap is open while it runs; the launcher says so.

| Request without a token | Before | After |
|---|---|---|
| Router: run a command, read a file | refused (401) | refused (401) |
| Model process: run a command, read a file, `/cors-proxy` | allowed | refused (403) |
| Model process: chat, status | allowed | allowed |

The last row stays open because this llama.cpp version does not check the token there. Local programs could
already ask a model through the hub without one.

b13304 also adds a built-in `background_task` tool. It only lists or stops background jobs, and the hub runs
commands itself, so a command's `background` option has no effect.

## New models (optional)

Presets for all three are in `models-preset.user.example.ini`, commented out. Two rules matter:

- **Split GGUF files.** The router lists each part (`-00001-of-00002`, ...) as a separate model, and the second
  part cannot load. Merge first: `llama-gguf-split --merge <first part> <single file>`.
- **Main model.** The hub and the gateway take the first id, alphabetically, that contains `qwen3.8` as the main
  model. OpenThai's id leaves that word out on purpose, and a second Qwen3.8 entry has to sort after
  `Qwen3.8-27B-UD-Q4_K_M`.

Measured on a laptop RTX 1000 Ada 6 GB without the external GPU, 64 GB RAM:

| Model | Speed | Notes |
|---|---|---|
| Qwen4-35B-A3B UD-IQ4_XS | 8-9 tok/s | Fastest of the three; read the test image correctly. Thai answers sometimes contained words from other languages |
| Inkling 2 Mini UD-Q4_K_XL | 2.8-7.5 tok/s | Thai fine, read the test image correctly. Always reasons first, hence `reasoning-effort = low`. Its card warns that with tools it may delete or overwrite files without asking, and that it can loop while reasoning |
| OpenThai 2.0 27B Q4_K_M | 1.2-1.4 tok/s | Read the test image correctly, but got a Thai general-knowledge question wrong several times, on both builds |

## Speed compared with b10984

Same machine, tok/s:

| | b10984 | b13304 |
|---|---|---|
| Qwen3.8-27B, Thai, DFlash drafting | 0.33 | 0.30 |
| Qwen3.8-27B, code, DFlash drafting (3 runs) | 2.57 / 1.79 / 2.43 | 1.62 / 2.68 / 1.81 |
| Qwen3.8-27B, Thai, no drafting | 1.33 | 1.37 |
| Qwen3.8-27B, code, no drafting | 1.33 | 1.42 |
| Qwen3-Coder-30B-A3B, Thai (2 runs) | 1.35 (first after loading) / 3.38 | 3.20 / 2.67 |
| Qwen3-Coder-30B-A3B, code (2 runs) | 2.52 / 3.18 | 3.29 / 2.11 |

The new build is not slower. With DFlash drafting on a partly offloaded 27B, Thai replies were about 4x slower
than without it, because only about 4% of the drafted Thai tokens were accepted; b10984 behaved the same. If you
use DFlash for code, a second preset entry for the same file (`model = ...`) without the `spec-*` keys gives a
faster choice for Thai.

## Going back to b10984

Set `$LlamaDir` in `start-qwen38.ps1` and `LLAMA_SERVER` in `gpu_profile.py` back to `C:\LLM\llama.cpp-b10984`,
remove the presets of models that need a newer build, and start the launcher again. This path has not been
tested end to end.
