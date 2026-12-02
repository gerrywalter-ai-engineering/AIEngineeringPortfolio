# Lizard-LLM

## Freelance engagement: native local LLM inference for Windows

| | |
| --- | --- |
| Engagement | Freelance, Senior Applied AI Engineer (inference engine and serving layer) |
| Period | Jun 2026 – Aug 2026, Community Edition release Nov 2026 |
| Domain | Local, offline LLM inference on ordinary Windows laptops and desktops |
| Stack | C++17, Direct3D 12, HLSL, GGUF, Node.js, OpenAI- and Ollama-compatible HTTP APIs |
| Public code | [lizard-llm-community](https://github.com/gerrywalter-ai-engineering/lizard-llm-community) (Apache-2.0) |

## The problem

Running a language model locally on Windows usually means CUDA, Python environments and guesswork about whether a model fits the machine. The goal was a runtime that checks the hardware, only offers models that will actually run, verifies every download, and serves an API that existing tools already speak, on integrated GPUs as well as discrete ones.

## My contribution

- **Native inference code** in C++ / Direct3D 12: quantized kernels (including a DP4A Q4_K shader), GGUF loader, KV and prefix cache, speculative decoding. Three runners, 91 C++ source and header files, 3 HLSL shaders, about 65,800 lines.
- **Two engines** in the open-source edition: `lizard-native` (Direct3D 12, weights stay resident on the GPU) and `caterpillar` (pre-planned compute graph with speculative decoding).
- **Serving layer:** OpenAI-compatible (`/v1/chat/completions`, `/v1/responses`) and Ollama-compatible (`/api/chat`) streaming APIs on `127.0.0.1`, so existing SDKs and tools work unchanged; BM25 retrieval with citations for local knowledge.
- **Model handling:** hardware scan with a plain-language fit verdict, GGUF downloads verified against their published SHA-256, reuse of models Ollama already has via hard links (no second download).
- **Benchmark discipline:** repeatable benchmark scripts against llama.cpp, raw results kept, and every number published with its conditions. About 1,200 test cases across 142 test files.

## Results (measured)

| Measurement | Result | Conditions |
| --- | --- | --- |
| Batch throughput vs. llama.cpp | **+23.6%** (12.53 vs. 10.37 tok/s, median of three runs) | i7-1165G7, Iris Xe, Llama 3.2 3B Q4, batch 16, same laptop |
| Time to first token, long prompts | about **2.6× faster** after batched prefill | release 1.2.59 |
| Single-stream decoding vs. llama.cpp | 0.79× | same setup; the gain is in batch mode |

The single-stream number stays in the table on purpose: local inference claims are easy to overstate, and a benchmark without its conditions and its weak spots is not evidence.

## Used elsewhere

The Community Edition serves as an offline provider in [TicketPilot](https://github.com/gerrywalter-ai-engineering/ticketpilot): contract tests pass against both engines, with tool calling and structured output emulated by the gateway where the engine ignores them.

## What this engagement shows

Systems-level AI engineering: reasoning from model formats and memory budgets down to GPU kernels, while keeping a product contract that a non-specialist can use to select, run, inspect and recover local AI.
