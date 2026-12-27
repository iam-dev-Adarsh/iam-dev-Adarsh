# Adarsh Singh

**I make large language models run faster on the GPU you already own.**

I build AI infrastructure in the open: Rust, CUDA, and measured numbers. I started in November 2026 and I ship in small, tested steps.

[Portfolio](https://iam-dev-Adarsh.github.io/portfolio/) · [Live demo](https://iam-dev-adarsh--velox-serve-serve.us-east.modal.run) · [Email](mailto:iamvoid03@gmail.com)

---

## Featured: velox-serve

A Rust inference server with CUDA-graph speculative decoding, an OpenAI-compatible API, per-tenant auth and rate limits, and a Next.js dashboard.

**Live demo:** [iam-dev-adarsh--velox-serve-serve.us-east.modal.run](https://iam-dev-adarsh--velox-serve-serve.us-east.modal.run). Send a prompt from the panel on my [portfolio](https://iam-dev-Adarsh.github.io/portfolio/), or call it with curl. The first request can take about 27 s to load the model.

Measured on an RTX 3050 Ti (4 GB laptop GPU), Qwen2.5-3B-Instruct Q4_K_M, 20 prompts:

| | Plain 3B | Speculative decoding |
|---|---:|---:|
| Mean tokens/sec | 23.14 | **25.61** (+10.7%) |
| Median tokens/sec | 23.70 | **25.55** |
| VRAM | 1.94 GB | **2.36 GB** |

- Greedy parity: **20/20** prompts give the exact same token IDs as plain decode.
- **16 of 16** concurrent requests finished coherently on the same 4 GB card.
- KV block pool returned to 0 blocks in use after every run, including cancelled streams.

11 engine tests | 29 server tests | [v0.1.0 release](https://github.com/iam-dev-Adarsh/velox-serve/releases/tag/v0.1.0) | [Good first issues open](https://github.com/iam-dev-Adarsh/velox-serve/issues)

## What else I have built

- **[ai-engineering-capstones](https://github.com/iam-dev-Adarsh/ai-engineering-capstones)**: a GPT trained from scratch, LoRA fine-tuning, a FastAPI model gateway, hybrid RAG search, a bounded SQLite agent. All with pytest and CI.
- **[The-first-principle](https://github.com/iam-dev-Adarsh/The-first-principle)**: 17 machine learning models rebuilt from math, with derivations, code and captured outputs.
- **[quant-engineering-capstones](https://github.com/iam-dev-Adarsh/quant-engineering-capstones)**: Kelly sizing Monte Carlo, market betas, volatility forecasts, checked by simulation.
- **[wrong-answers](https://github.com/iam-dev-Adarsh/wrong-answers)**: a public archive of cases where a language model stated something false as fact.

## Open source contributions

- **[mcpx](https://github.com/rohitgollarahalli/mcpx)**: MCP security gateway. Merged PR #366 (add `-validate` flag to check config and exit) and PR #369 (report the context cost of tool definitions in `mcpx scan`).
- **[Rust-GPU / VulkanShaderExamples](https://github.com/rust-gpu/VulkanShaderExamples)**: refreshing shaders to current rust-gpu and adding a GPU benchmark harness (PR #10 reviewed).
- **[Meshery](https://github.com/meshery/meshery)**: workspace design visibility filter, with regression tests (PR #25907 in review).

## How I work

- I write the derivation before the code.
- I measure on real hardware and keep the number, even when it is small.
- I add a test that can fail.
- I leave the assumptions next to the result.

---

Open to early-career AI infrastructure and inference roles, remote. Best reach: [iamvoid03@gmail.com](mailto:iamvoid03@gmail.com).
