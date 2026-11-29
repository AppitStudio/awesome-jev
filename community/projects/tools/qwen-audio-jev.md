# Qwen-Audio-Jev (open audio decision models answering Choice, Noul and Score questions about speech, sound and music in one pass)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Open audio decision models from the QwenAudio team: given audio, a question and an explicit answer space, a decision head returns option probabilities, a yes probability or a rating in one forward pass, with no generated text to parse. Covers audio question answering, sound and music recognition, speaker verification, turn completion and audio quality; the compact Tiny model also streams speech-activity and SNR probabilities every 160 ms. Two variants (Base on a Qwen3.5 MoE backbone, Tiny on Qwen3.5-0.8B) with a CLI and Python API; technical report on arXiv. Independent of TypeSafe; it borrows Jev's typed-question format and is not an official Jev release.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/QwenAudio/Qwen-Audio-Jev) |
| Maintainer | [QwenAudio](https://github.com/QwenAudio). Independently curated. |
| Format | Python package + CLI (PyTorch, Transformers 5.3, CUDA) |
| Requirements | Linux, Python 3.10–3.12, a CUDA GPU with matching PyTorch and TorchAudio, and the downloaded weights. |
| License | [MIT (code); weights CC BY-NC-SA 4.0](https://github.com/QwenAudio/Qwen-Audio-Jev/blob/00bf65239262dbb40ac5ebaae8d058348938784a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/qwen_audio_jev/protocol.py`](https://github.com/QwenAudio/Qwen-Audio-Jev/blob/00bf65239262dbb40ac5ebaae8d058348938784a/src/qwen_audio_jev/protocol.py) at the pinned commit. |

## When to use

- Researchers and developers who need typed audio decisions (classification, verification, voice activity) from a local model.
- Mismatch: commercial use of the weights (CC BY-NC-SA 4.0), or text-only Jev work.

## How it works

`src/qwen_audio_jev/protocol.py` defines the Choice, Noul and Score request and answer format the CLI and Python API use; inference runs locally on the downloaded checkpoints and makes no TypeSafe calls. Integration evidence: [`src/qwen_audio_jev/protocol.py`](https://github.com/QwenAudio/Qwen-Audio-Jev/blob/00bf65239262dbb40ac5ebaae8d058348938784a/src/qwen_audio_jev/protocol.py).

## Get started

Clone, run the setup script, point `JEV_CHECKPOINT` at a downloaded checkpoint and run a request.

```sh
git clone https://github.com/QwenAudio/Qwen-Audio-Jev && cd Qwen-Audio-Jev
python scripts/setup_hf.py --venv .venv && source .venv/bin/activate
export JEV_CHECKPOINT=/path/to/jev-hf
qwen-audio-jev --input examples/choice.json --output runs/choice.json
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Technical report: [arxiv.org/abs/2610.21614](https://arxiv.org/abs/2610.21614)
- Audio demos: [qwenaudio.github.io/qwen-audio-jev/](https://qwenaudio.github.io/qwen-audio-jev/)

## Limits and data handling

Code is MIT, but the Hugging Face weights (goodwin71/Qwen-Audio-Jev-Base and -Tiny) are CC BY-NC-SA 4.0, so non-commercial only. Reported benchmarks are the authors' own and were not reproduced.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 00bf65239262](https://github.com/QwenAudio/Qwen-Audio-Jev/tree/00bf65239262dbb40ac5ebaae8d058348938784a). Inspected the README, LICENSE, THIRD_PARTY_NOTICES, docs/huggingface.md and `src/qwen_audio_jev/protocol.py` at the pinned commit; confirmed the arXiv report (2610.21614) and the Tiny weights page licence (CC BY-NC-SA 4.0); nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
