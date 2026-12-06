# d3-edge-mlx by gavin-ali (an Apple Silicon MLX port of the open vllm-sr/d3-edge decision model, served locally over the System One API and benchmarked against Jev)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A native MLX runtime for the open `vllm-sr/d3-edge` decision model (Apache-2.0 weights on Hugging Face) on Apple Silicon Macs. It answers choice, yes/no and score questions in one forward pass with no output tokens, through a local `POST /v1/systemone` (and `/v1/decisions`) server, so System One clients can point at it. The maintainer reports about 266 MiB memory in 4-bit and about 42 ms per warm decision on an M3 Max, and a 32-question comparison where cloud Jev also scored 32/32. Not affiliated with TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/gavin-ali/d3-edge-mlx) |
| Maintainer | [gavin-ali](https://github.com/gavin-ali). Independently curated. |
| Format | Python package on MLX with a standard-library HTTP server, benchmarks and a snake game demo |
| Requirements | An Apple Silicon Mac with Python and MLX; the d3-edge weights downloaded from Hugging Face. No TypeSafe key (only for the optional cloud comparison). |
| License | [Apache-2.0](https://github.com/gavin-ali/d3-edge-mlx/blob/37fbfd373c259722962f7f18f02d0fe7cc0ff019/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`d3_edge_mlx/server.py`](https://github.com/gavin-ali/d3-edge-mlx/blob/37fbfd373c259722962f7f18f02d0fe7cc0ff019/d3_edge_mlx/server.py) at the pinned commit. |

## When to use

- Mac users who want an offline decision model that speaks the System One API, e.g. for local guardrails.
- Mismatch: teams that want Jev itself; this is an independent model and does not call TypeSafe in normal use.

## How it works

`d3_edge_mlx/server.py` implements `GET /v1/models`, `POST /v1/systemone` and `POST /v1/decisions` on the MLX model; `scripts/benchmark_cloud.py` runs the same questions against Jev and Gemini Decision 1 for comparison. Integration evidence: [`d3_edge_mlx/server.py`](https://github.com/gavin-ali/d3-edge-mlx/blob/37fbfd373c259722962f7f18f02d0fe7cc0ff019/d3_edge_mlx/server.py).

## Get started

Download the weights, then run the server or the snake demo.

```sh
git clone https://github.com/gavin-ali/d3-edge-mlx.git && cd d3-edge-mlx
pip install -e .
hf download vllm-sr/d3-edge --local-dir ~/models/d3-edge
python -m d3_edge_mlx.snake --model-dir ~/models/d3-edge --quantize-bits 4 --safety-layer
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- d3-edge weights: [huggingface.co/vllm-sr/d3-edge](https://huggingface.co/vllm-sr/d3-edge)
- Chinese README: [github.com/gavin-ali/d3-edge-mlx/blob/37fbfd373c259722962f7f18f02d0fe7cc0ff019/README.zh-CN.md](https://github.com/gavin-ali/d3-edge-mlx/blob/37fbfd373c259722962f7f18f02d0fe7cc0ff019/README.zh-CN.md)

## Limits and data handling

Runs locally; no data leaves your machine except in the optional cloud benchmark. Speed and accuracy figures are the maintainer's own small benchmarks. The model weights keep their own Apache-2.0 licence.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 37fbfd373c25](https://github.com/gavin-ali/d3-edge-mlx/tree/37fbfd373c259722962f7f18f02d0fe7cc0ff019). Inspected the README, LICENSE and `d3_edge_mlx/server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
