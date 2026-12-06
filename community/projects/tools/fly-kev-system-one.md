# Fly Kev System One by Lucas Van De Weerd (Kev-0.8B decisions adjusted by a learned 80-cell fruit-fly circuit, served over the System One API)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

An experimental decision model that runs the open Kev-0.8B encoder and pointer head, then passes each option's score through a learned 80-cell circuit wired from the FlyEM fruit-fly connectome, which adds a residual to the score. It answers choice, yes/no and rating questions, runs on CPU, and serves a local `/v1/systemone` endpoint. On the maintainer's held-out pilot set it reports 77.3% top-option accuracy versus 73.1% for Kev alone. Weights (with GGUF and MLX versions) are on Hugging Face. Not affiliated with TypeSafe.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Gitguy268/fly-system-one) |
| Maintainer | [Lucas Van De Weerd](https://github.com/Gitguy268). Independently curated. |
| Format | Python (PyTorch) inference script + local HTTP server; weights on Hugging Face |
| Requirements | Python 3.12 with the listed requirements; the trained head plus the Kev adapter and Qwen3.5-0.8B base downloaded from Hugging Face. CPU is enough. No TypeSafe key. |
| License | [MIT](https://github.com/Gitguy268/fly-system-one/blob/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`decide.py`](https://github.com/Gitguy268/fly-system-one/blob/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e/decide.py) at the pinned commit. |

## When to use

- Researchers curious about biologically wired heads on top of small decision models, or who want a CPU-only System One endpoint.
- Mismatch: teams that want Jev itself; this is an independent research model and does not call TypeSafe.

## How it works

`decide.py` reads a System One-shaped request from stdin or serves `POST /v1/systemone` on localhost; `bundle/kev/api.py` maps the TypeSafe-compatible request and response shapes onto Kev's pointer primitive, and `fly_head.py` applies the circuit. Integration evidence: [`decide.py`](https://github.com/Gitguy268/fly-system-one/blob/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e/decide.py).

## Get started

Download the weights from Hugging Face, install requirements and run the example.

```sh
git clone https://github.com/Gitguy268/fly-system-one.git && cd fly-system-one
python -m pip install -r requirements.txt huggingface_hub
hf download Lucasgitguy-co/Fly-Kev-System-One --include "runs/*" --local-dir .
# also download the Kev adapter and Qwen base (see README)
python decide.py < example.json
python decide.py --port 8009   # POST /v1/systemone
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Weights on Hugging Face: [huggingface.co/Lucasgitguy-co/Fly-Kev-System-One](https://huggingface.co/Lucasgitguy-co/Fly-Kev-System-One)
- Example request: [github.com/Gitguy268/fly-system-one/blob/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e/example.json](https://github.com/Gitguy268/fly-system-one/blob/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e/example.json)

## Limits and data handling

Runs locally. Accuracy figures are the maintainer's own pilot-set results. The README's run commands point at the author's own virtualenv path; adapt them. Circuit data is CC BY 4.0 (FlyEM), Kev and Qwen are Apache-2.0.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 8a419551f66b](https://github.com/Gitguy268/fly-system-one/tree/8a419551f66b01f9f1ee5570d4aa2f1cd411eb8e). Inspected the README, LICENSE and `decide.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
