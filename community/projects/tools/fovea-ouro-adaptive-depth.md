# Fovea by Héctor Martínez (an open 2.6B looped decision model served over the System One API, spending more loops on hard decisions)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

An open typed-decision engine on ByteDance's Ouro-2.6B looped transformer with a LoRA adapter and a compact readout head: it answers choice, yes/no and score questions with calibrated probabilities and no generated tokens, running the shared layers one to four times per request and stopping early when it is confident. It serves TypeSafe's `/v1/systemone` request shape, so System One clients can point at it, fits in about 2.9 GB of VRAM with FP8, and reports 87.9% on the public English JevBench v1 split and 73.6% on DecisionBench (self-run on one RTX 4070 Ti SUPER). Not affiliated with TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/hectormh88/fovea) |
| Maintainer | [Héctor Martínez](https://github.com/hectormh88). Independently curated. |
| Format | Python server + CLI (uv, Docker) with LoRA adapter on Hugging Face |
| Requirements | An NVIDIA GPU with CUDA 12.8+ (FP8 needs SM 8.9+), Python 3.12–3.13 and uv; the adapter (`hectormh/fovea-2.6b`) and base model download on first launch. No TypeSafe key. |
| License | [Apache-2.0](https://github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/fovea/server.py`](https://github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/src/fovea/server.py) at the pinned commit. |

## When to use

- Researchers and self-hosters who want a small, local decision model that speaks the System One API, or who study adaptive compute for decisions.
- Mismatch: teams that want Jev itself; this is an independent model and does not call TypeSafe.

## How it works

`src/fovea/server.py` implements `POST /v1/systemone` (state plus typed questions in, probabilities, label and loops used out); `src/fovea/types.py` formats answers to the System One and JevBench v1.5 contracts. Integration evidence: [`src/fovea/server.py`](https://github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/src/fovea/server.py).

## Get started

Install with uv and start the server (or build the Docker image), then call it like the System One API.

```sh
git clone https://github.com/hectormh88/fovea.git && cd fovea
uv sync
uv run fovea serve --host 127.0.0.1 --port 8088 --fp8
# then POST to http://127.0.0.1:8088/v1/systemone
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Model card: [github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/MODEL_CARD.md](https://github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/MODEL_CARD.md)
- Adapter on Hugging Face: [huggingface.co/hectormh/fovea-2.6b](https://huggingface.co/hectormh/fovea-2.6b)
- Evaluation script: [github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/scripts/evaluate.py](https://github.com/hectormh88/fovea/blob/698102dac1359cc0c01b4ae9e14cebe2b2e89304/scripts/evaluate.py)

## Limits and data handling

Runs locally; no data leaves your machine. Benchmark figures are the maintainer's own runs on public splits (the hidden JevBench v1.5 split is not included), not official leaderboard results. The base model and datasets keep their own licences.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 698102dac135](https://github.com/hectormh88/fovea/tree/698102dac1359cc0c01b4ae9e14cebe2b2e89304). Inspected the README, LICENSE and `src/fovea/server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
