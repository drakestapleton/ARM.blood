<p align="center">
  <img src="media/brand/banner.webp" alt="ARM.blood: an electrified blood drop with a blue Omega core. A language model on your CPU, compiled by Omega for 64-bit Arm." width="100%">
</p>
<p align="center">
  <img src="media/brand/badge-license.png" alt="License: MIT" height="28">
  <a href="https://github.com/drakestapleton/omega-mv"><img src="media/brand/badge-compiler.png" alt="Compiler: Omega 2.1.7" height="28"></a>
  <a href="#run-it"><img src="media/brand/badge-gpu.png" alt="CPU: 64-bit Arm" height="28"></a>
  <a href="#serve-it"><img src="media/brand/badge-api.png" alt="API: OpenAI-style" height="28"></a>
  <a href="#the-checks"><img src="media/brand/badge-coldstart.png" alt="Checks: match NumPy" height="28"></a>
  <img src="media/brand/badge-decode.png" alt="Binary: 103 KB" height="28">
</p>

# ARM.blood: a language model on 64-bit Arm, compiled by Omega

Chat with a real trained language model on a plain CPU. The engine is written in Omegese, from the file reader to the web server, and builds into one static 103 KB program for 64-bit Arm Linux that needs no libraries. It runs the [SmolLM2](https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct) models from ordinary GGUF files.

<img src="media/brand/header-serve.png" alt="" width="100%">

## Run it

On 64-bit Arm Linux:

```sh
git clone https://github.com/drakestapleton/ARM.blood && cd ARM.blood
sh build.sh                      # fetches the Omega compiler once, then builds out/blood
MODEL=$(sh get-model.sh)         # fetches SmolLM2-135M-Instruct once, 145 MB
out/blood --model $MODEL --prompt "Why is the sky blue?"
out/blood --model $MODEL --chat
```

`out/blood` with no options lists the rest: random answers with `--temperature`, `--top-p` and `--seed`, longer answers with `--max-tokens`, and more.

## Serve it

```sh
out/blood --model $MODEL --serve 8080
```

Open `http://127.0.0.1:8080` for a chat page, or point any OpenAI-style client at `http://127.0.0.1:8080/v1`:

```sh
curl http://127.0.0.1:8080/v1/chat/completions \
  -d '{"messages":[{"role":"user","content":"What is the capital of France?"}],"stream":true}'
```

It has `/v1/chat/completions`, `/v1/completions`, `/v1/models` and `/health`, with streaming, stop words, `temperature`, `top_p`, `seed` and `max_tokens`. A follow-up question reuses what it has already read. It answers one request at a time and listens on your own computer only, unless you give `--host`.

<img src="media/brand/header-scoreboard.png" alt="" width="100%">

## The checks

`sh check.sh` runs these. It needs `python3` with NumPy, and fetches the 16-bit model file too (271 MB).

| Check, 2026-12-31 with Omega 2.1.7 | Result |
|---|---|
| Next-token scores against a separate NumPy model, 16-bit file | agree to about **one part in a million** |
| Whole answers against llama.cpp, same 16-bit file | **6 of 6** the same, word for word |
| Tokenizer against Hugging Face's original | **216 of 216** texts the same |
| Scores on Arm and on x86-64 | **identical, bit for bit** (x86-64 under emulation) |
| Web server: answers, streaming, bad requests | **34 of 34** pass |
| Broken model files | **6 of 6** refused, changed weights caught |
| Speed, 8-bit file, one DGX Spark Cortex-X925 core | **78 tokens per second**, prompt read at 105 per second |
| Speed, 16-bit file, same core | **36 tokens per second** |
| Blood model checks, DGX Spark Grace cores | **11 of 11** pass |

The speed was measured while other programs kept the machine busy. On the same core and files, llama.cpp 55070e61 with one thread reaches about 145 and 68 tokens per second. Most of the gap is the bounds check Omega keeps on every memory access.

An 8-bit file rounds every weight, so its answers can differ from the 16-bit ones. Its scores are off by about 4%, the same as llama.cpp's with the same file.

<img src="media/brand/header-models.png" alt="" width="100%">

## What's in it

| Part | What it does |
|---|---|
| `engine/gguf.om` | reads the model file: F32, F16, BF16, Q8_0, Q4_0 and Q4_1 weights |
| `engine/tok.om` | the tokenizer |
| `engine/model.om` | the transformer, with a key and value cache |
| `engine/vec_a64.om` | the fast matrix loops in NEON |
| `engine/generate.om` | chat form, choosing tokens, stop words |
| `engine/serve.om`, `engine/page.html` | the web server and its chat page |
| `check/` | the outside references and the tests |
| `lib/`, `checks/`, `run.sh` | the same kind of transformer as a short [Blood](#how-it-works) program, to read and learn from |

It runs the SmolLM2 family. Other GGUF files are refused with a plain message.

<img src="media/brand/header-how.png" alt="" width="100%">

## How it works

```mermaid
flowchart LR
  G["GGUF model file"] --> P
  E["Engine in Omegese"] --> O(["omc<br/>Omega compiler"])
  O --> P["one 64-bit Arm program"]
  P --> T["terminal chat"]
  P --> S["web page and API"]
```

Omega compiles straight to 64-bit Arm machine code. Blood is a small systems language with checked ownership, and Omega compiles it too.

<img src="media/brand/header-more.png" alt="" width="100%">

## Up next

1. Use several cores at once.
2. Narrow the speed gap to llama.cpp.
3. More model families and tokenizers.

<img src="media/brand/header-license.png" alt="" width="100%">

## License and Attribution

MIT License. See [LICENSE](LICENSE) and [NOTICE](NOTICE). The SmolLM2 models are by Hugging Face under the Apache License 2.0 and are downloaded, not included. Arm and Cortex are trademarks of Arm Limited; NVIDIA, Grace and DGX are trademarks of NVIDIA. ARM.blood is an independent project by Drake Stapleton.

<p align="center"><picture><source media="(prefers-color-scheme: light)" srcset="media/hub/head-arm-light.webp"><source media="(prefers-color-scheme: dark)" srcset="media/hub/head-arm.webp"><img src="media/hub/head-arm.webp" width="100%" alt="ARM.blood: A language model on 64-bit Arm, compiled by Omega. Its drop hops on a chip."></picture></p>

<p align="center"><a href="https://github.com/drakestapleton/cuda.blood">CUDA</a> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/AMD.blood">AMD</a> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/Intel.blood">Intel</a> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/Apple.blood">Apple</a> &nbsp;·&nbsp; <b>ARM</b> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/x86.blood">x86</a> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/SPIR.blood">SPIR</a> &nbsp;·&nbsp; <a href="https://github.com/drakestapleton/WebGPU.blood">WebGPU</a><br><a href="https://github.com/drakestapleton">All my projects</a></p>
