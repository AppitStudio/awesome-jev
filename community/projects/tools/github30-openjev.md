# OpenJev by Tomofumi Inoue (GitHub30) (runs any Hugging Face instruct model as a System One-style decider with a TypeSafe-compatible /v1/systemone server)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Python implementation of the System One idea on open-weight instruct models (Qwen, Llama, Gemma, SmolLM and others): each Noul, Choice or Score question is answered from one forward pass over the closed option set, without sampling tokens, and all questions in a request share one cached `state`. It exposes `POST /v1/systemone` and `GET /v1/models` in TypeSafe's request and response shapes so the official `typesafe-sdk` works unchanged, and includes temperature calibration and a LoRA fine-tuning script. Independent of TypeSafe; it does not run Jev, and quality depends on the base model. Japanese README. Distinct from the other listed projects named OpenJev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/GitHub30/OpenJev) |
| Maintainer | [Tomofumi Inoue (GitHub30)](https://github.com/GitHub30). Independently curated. |
| Format | Python package, CLI and FastAPI server |
| Requirements | Python with uv; a GPU recommended (CUDA PyTorch); a Hugging Face model. |
| License | [MIT](https://github.com/GitHub30/OpenJev/blob/aae11e1b56e9472c1e67b231a717e70709f6a3a6/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/openjev/server.py`](https://github.com/GitHub30/OpenJev/blob/aae11e1b56e9472c1e67b231a717e70709f6a3a6/src/openjev/server.py) at the pinned commit. |

## When to use

- Researchers and developers who want to prototype System One-style decisions locally with open models.
- Mismatch: Jev itself; answers come from the open base model you choose.

## How it works

`src/openjev/server.py` serves the TypeSafe-compatible `/v1/systemone` endpoint, scoring each question's options from the model's logits; `src/openjev/schema.py` mirrors TypeSafe's request and response shapes. Integration evidence: [`src/openjev/server.py`](https://github.com/GitHub30/OpenJev/blob/aae11e1b56e9472c1e67b231a717e70709f6a3a6/src/openjev/server.py).

## Get started

Install from source, then serve a model and point `typesafe-sdk` at it.

```sh
git clone https://github.com/GitHub30/OpenJev.git && cd OpenJev
uv venv && uv pip install -e ".[hf,server,dev]"
openjev serve --help
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Colab quickstart: [github.com/GitHub30/OpenJev/blob/main/notebooks/OpenJev_Quickstart.ipynb](https://github.com/GitHub30/OpenJev/blob/main/notebooks/OpenJev_Quickstart.ipynb)

## Limits and data handling

Inference runs on your own hardware. No RL-based calibration training like Jev's; only temperature scaling and supervised LoRA.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit aae11e1b56e9](https://github.com/GitHub30/OpenJev/tree/aae11e1b56e9472c1e67b231a717e70709f6a3a6). Inspected the README, LICENSE and `src/openjev/server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
