# MiniCPM5-2B-Jev

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Open-source single-pass calibrated System 1 decision model built on MiniCPM5-2B that serves Jev-compatible `/v1/systemone` choice, noul, and score decisions without text generation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/yuting-ai/minicpm5-2b-jev) |
| Maintainer | [yuting-ai](https://github.com/yuting-ai). Independently curated. |
| Format | Python open-weight model, training code & `/v1/systemone` server (Apache-2.0) |
| Requirements | Python, PyTorch/Transformers dependencies in `requirements.txt`, a GPU or CPU capable of running a 2B model, and weights from Hugging Face (`ytbai/MiniCPM5-2B-Jev`). |
| License | [Apache-2.0](https://github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`serve.py`](https://github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/serve.py) at the pinned commit. |

## When to use

- You want to self-host a compact (2B-parameter) open-weight System One decision model behind a Jev-compatible `/v1/systemone` API.
- You are researching single-pass decision heads, marginal prior debiasing, and per-type temperature scaling on JevBench.

## How it works

Built on OpenBMB's MiniCPM5-2B, `model.py` reads out hidden states for `choice`, `noul`, and `score` question branches in a single forward pass with class-balanced prior debiasing and temperature scaling, and `serve.py` serves requests on `/v1/systemone`. Integration evidence: [`serve.py`](https://github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/serve.py).

## Get started

```sh
git clone https://github.com/yuting-ai/minicpm5-2b-jev.git
cd minicpm5-2b-jev
pip install -r requirements.txt
# Download weights per README and run serve.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/serve.py](https://github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/serve.py)
- Project README: [github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/README.md](https://github.com/yuting-ai/minicpm5-2b-jev/blob/a1f5a91dfa1863d24715d8f764eaca9fabde7e07/README.md)

## Limits and data handling

Independent open-weight model reproducing the `/v1/systemone` interface, not TypeSafe's Jev model. JevBench and `decision-v7` benchmark scores reported in the README are the author's own and were not reproduced on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit a1f5a91dfa18](https://github.com/yuting-ai/minicpm5-2b-jev/tree/a1f5a91dfa1863d24715d8f764eaca9fabde7e07). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
