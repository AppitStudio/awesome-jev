# PGuard-Jev by lanzer-tree (a Jev-style probe head on a frozen Qwen3.5-4B, trained on the Open-Jev dataset to output choice, yes/no and score probabilities; does not call TypeSafe)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

A research implementation that reads option probabilities directly from a frozen Qwen3.5-4B's hidden states instead of generating text. A trainable 86M-parameter probe head, built on Alibaba's PGuard feature-extraction design (gated layer selection, multi-scale causal averaging and attention fusion), handles the three Open-Jev v1.1 task types: choice, noul and score. The README reports 0.80 argmax accuracy on test and out-of-distribution splits with low calibration error after temperature scaling, and compares it with the backbone's zero-shot generation. It is not the official Open-Jev model, which adapts the backbone with LoRA.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/lanzer-tree/PGuard-Jev) |
| Maintainer | [lanzer-tree](https://github.com/lanzer-tree). Independently curated. |
| Format | Python research code (PyTorch training and evaluation scripts) |
| Requirements | Python with the listed requirements and a large GPU (96 GB+ recommended; about 123 GB peak at batch 32). No TypeSafe key. |
| License | [Apache-2.0](https://github.com/lanzer-tree/PGuard-Jev/blob/cb61c0eddb266264ccab87a84011cc3e4a2c4919/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jev/model.py`](https://github.com/lanzer-tree/PGuard-Jev/blob/cb61c0eddb266264ccab87a84011cc3e4a2c4919/src/jev/model.py) at the pinned commit. |

## When to use

- Researchers studying open, non-generative decision readouts in the Jev style.
- Mismatch: a ready-to-use decision API; this is training code that needs a very large GPU.

## How it works

`src/jev/model.py` defines option-slot heads for choice, noul and score over per-layer hidden states of the frozen backbone; `src/train_jev.py` trains on ZefanCai/Open-Jev-v1.1 and `src/calibrate_jev.py` fits a temperature. It never contacts TypeSafe. Integration evidence: [`src/jev/model.py`](https://github.com/lanzer-tree/PGuard-Jev/blob/cb61c0eddb266264ccab87a84011cc3e4a2c4919/src/jev/model.py).

## Get started

Install requirements, download the backbone and dataset, then run the training or evaluation scripts.

```sh
git clone https://github.com/lanzer-tree/PGuard-Jev.git && cd PGuard-Jev
pip install -r requirements.txt
python scripts/download_model.py && python scripts/download_dataset.py
bash scripts/prepare_data.sh && bash scripts/train_full_option.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Open-Jev dataset: [huggingface.co/datasets/ZefanCai/Open-Jev-v1.1](https://huggingface.co/datasets/ZefanCai/Open-Jev-v1.1)
- PGuard upstream: [github.com/Alibaba-AAIG/PGuard](https://github.com/Alibaba-AAIG/PGuard)

## Limits and data handling

All results are the maintainer's own. The README points to released probe weights under `output/jev_probe_option_full/`, but that folder is not in the repository at the reviewed commit. Not affiliated with TypeSafe.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit cb61c0eddb26](https://github.com/lanzer-tree/PGuard-Jev/tree/cb61c0eddb266264ccab87a84011cc3e4a2c4919). Inspected the README, LICENSE and `src/jev/model.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
