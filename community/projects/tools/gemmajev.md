# GemmaJev by Minho Ryu (Gemma 3 270M trained with Tunix to score candidate game actions Jev-style, with ViZDoom and maze demos)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Independent model research: Gemma 3 270M IT is trained with Google's Tunix to take an observation, a question and candidate answers and return a probability for each candidate from one batched forward pass, with no decoded JSON. Demos replay Jev, NanoJev and GemmaJev side by side in ViZDoom (aim and fire) and 50x50 mazes, where code handles walls and backtracking. Weights are on Hugging Face (Transformers and an MLX build for Apple silicon); built on NanoJev's interface and prepared for a DevFest Surabaya 2026 talk. Not affiliated with Google or TypeSafe and not Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/bzantium/gemmajev) |
| Maintainer | [Minho Ryu](https://github.com/bzantium). Independently curated. |
| Format | Python package (JAX/Tunix training; Transformers, MLX and vLLM inference) |
| Requirements | Python 3.12; CPU is enough for inference, one Linux GPU and Gemma access on Hugging Face for training. Recorded demos play with plain Python. |
| License | [Apache-2.0 (code); weights under the Gemma terms](https://github.com/bzantium/gemmajev/blob/7c7349c56bc552539de142697ce7d20156c798fc/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`gemmajev/interface.py`](https://github.com/bzantium/gemmajev/blob/7c7349c56bc552539de142697ce7d20156c798fc/gemmajev/interface.py) at the pinned commit. |

## When to use

- Researchers and game-AI hobbyists exploring tiny open candidate-scoring models with a Jev-like interface.
- Mismatch: a Jev replacement for general decisions; it is trained on these game tasks.

## How it works

`gemmajev/interface.py` pairs the model's candidate scores with names in a Jev-style state/question/candidate interface; it makes no TypeSafe calls (Jev appears only in recorded comparison demos). Integration evidence: [`gemmajev/interface.py`](https://github.com/bzantium/gemmajev/blob/7c7349c56bc552539de142697ce7d20156c798fc/gemmajev/interface.py).

## Get started

Play the recorded demos, or download the weights and run a sample request on CPU.

```sh
git clone https://github.com/bzantium/gemmajev && cd gemmajev
python3 -m http.server 8000 --directory demos   # recorded demos
python3.12 -m venv .venv-hf && .venv-hf/bin/pip install -r requirements/transformers.txt
# then follow docs/huggingface.md to fetch bzantium/gemma-3-270m-jev and run examples/predict.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Hugging Face model: [huggingface.co/bzantium/gemma-3-270m-jev](https://huggingface.co/bzantium/gemma-3-270m-jev)

## Limits and data handling

Weights follow the Gemma terms, separate from the Apache-2.0 code; comparison clips come from an earlier checkpoint and are accelerated recordings.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit 7c7349c56bc5](https://github.com/bzantium/gemmajev/tree/7c7349c56bc552539de142697ce7d20156c798fc). Inspected the README, LICENSE and `gemmajev/interface.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
