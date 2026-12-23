# SafeLine

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Multimodal safety and security decision-guardrail training and inference framework built around the Jev System One paradigm, with warmup/SFT/RLCD training and a `/v1/systemone` server.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ZJUICSR/SafeLine) |
| Maintainer | [ZJUICSR](https://github.com/ZJUICSR). Independently curated. |
| Format | Python multimodal decision-model training & serving framework (Apache-2.0) |
| Requirements | Python, PyTorch and dependencies in `requirements.txt`, GPU hardware for LoRA/full/FSDP2 training or inference, and supported base models (Qwen3.5/3.8/4, Gemma4, Muse-Glimmer). |
| License | [Apache-2.0](https://github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`safeline/serve.py`](https://github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/safeline/serve.py) at the pinned commit. |

## When to use

- You want to train or fine-tune open-weight multimodal (image + text) safety/security guardrail models using a Jev-style 3-stage pipeline (warmup, SFT, RLCD).
- You want a TypeSafe System One (`/v1/systemone`) compatible inference server for custom-trained guardrail models.

## How it works

SafeLine implements a 43-slot decision-head protocol (up to 32 choice options plus noul/score) across multiple multimodal backbones with FSDP2/LoRA training and exposes a System One compatible HTTP server in `safeline/serve.py`. Integration evidence: [`safeline/serve.py`](https://github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/safeline/serve.py).

## Get started

```sh
git clone https://github.com/ZJUICSR/SafeLine.git
cd SafeLine
pip install -r requirements.txt
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/safeline/serve.py](https://github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/safeline/serve.py)
- Project README: [github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/README.md](https://github.com/ZJUICSR/SafeLine/blob/1c49852f8e29e4e166191c216b941c9933b89ca7/README.md)

## Limits and data handling

Explicitly marked Work in Progress in the upstream README; interfaces and training configs may change. Independent research implementation (not TypeSafe's Jev weights); training and serving were not run on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 1c49852f8e29](https://github.com/ZJUICSR/SafeLine/tree/1c49852f8e29e4e166191c216b941c9933b89ca7). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
