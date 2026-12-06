# Sav by Sahen (open 0.8B and 4B English and Japanese decision models served locally over the System One API, with a small-to-large cascade)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A local decision engine with its own open models fine-tuned from Qwen3.5 (Sav-0.8B and Sav-4B, weights on Hugging Face): it answers yes/no, choice and score questions with probabilities in one forward pass, in English and Japanese, through a local `/v1/systemone` endpoint, so System One clients can point at it. A cascade answers easy queries on 0.8B and escalates uncertain or longer ones to 4B. It ships a Python client, a `sav-check` CLI for shell-command and prompt-injection guardrails and a playground UI, and reports 84.0% on JevBench-231 for Sav-4B (self-run). Not affiliated with TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sahenjp/sav) |
| Maintainer | [Sahen](https://github.com/sahenjp). Independently curated. |
| Format | Python server + client + CLI on llama.cpp (also PyTorch or OpenAI-compatible backends), GGUF weights on Hugging Face |
| Requirements | Python 3.12–3.13; 2 GB VRAM or CPU for Sav-0.8B, about 8 GB VRAM for the 4B and the cascade. No TypeSafe key. |
| License | [Apache-2.0](https://github.com/sahenjp/sav/blob/e5ab76ff0ad29221400383914a88790d29aa60bf/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`sav/server.py`](https://github.com/sahenjp/sav/blob/e5ab76ff0ad29221400383914a88790d29aa60bf/sav/server.py) at the pinned commit. |

## When to use

- Self-hosters who want a small local decision model that speaks the System One API, especially for Japanese or guardrail checks.
- Mismatch: teams that want Jev itself; this is an independent model and does not call TypeSafe.

## How it works

`sav/server.py` implements `POST /v1/systemone` (state plus typed questions in, probabilities and confidence out) on top of llama.cpp, with the 0.8B→4B cascade escalating below a confidence threshold; `sav/schema.py` follows the System One request and response shapes. Integration evidence: [`sav/server.py`](https://github.com/sahenjp/sav/blob/e5ab76ff0ad29221400383914a88790d29aa60bf/sav/server.py).

## Get started

Install, fetch llama-server and the public weights, and start the cascade server.

```sh
git clone https://github.com/sahenjp/sav.git && cd sav
python3 -m venv .venv && .venv/bin/pip install -e .
./scripts/setup_llama_server.sh
./scripts/download_models.sh
SAV_PROFILE=balanced ./scripts/serve_cascade.sh
# then POST to http://127.0.0.1:8000/v1/systemone
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sav-4B weights: [huggingface.co/sahenjp/Sav-4B](https://huggingface.co/sahenjp/Sav-4B)
- Sav-0.8B weights: [huggingface.co/sahenjp/Sav-0.8B](https://huggingface.co/sahenjp/Sav-0.8B)
- Japanese README: [github.com/sahenjp/sav/blob/e5ab76ff0ad29221400383914a88790d29aa60bf/README_JA.md](https://github.com/sahenjp/sav/blob/e5ab76ff0ad29221400383914a88790d29aa60bf/README_JA.md)

## Limits and data handling

Runs locally; no data leaves your machine. Benchmark figures are the maintainer's own local measurements, not official leaderboard results. Base models keep their own licences (Apache-2.0).

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit e5ab76ff0ad2](https://github.com/sahenjp/sav/tree/e5ab76ff0ad29221400383914a88790d29aa60bf). Inspected the README, LICENSE and `sav/server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
