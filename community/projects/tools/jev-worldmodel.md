# jev_worldmodel by whale1510 (Android GUI agent where Jev picks each action, with a world model checking low-confidence steps)

[All projects](../README.md) · [Browser and computer use](README.md#browser-and-computer-use)

A research Android GUI agent evaluated on AndroidWorld (116 tasks). Jev 1.14 picks each step's action from the screen's accessibility elements; when its confidence is low, a local Qwen3-VL-8B world model predicts how the screen would change for the top candidates, and Jev checks which prediction moves toward the goal. Reported single runs: 43/116 with the lookahead, 42 without the world-model prediction, and 39 with Jev alone.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/whale1510/jev_worldmodel) |
| Maintainer | [whale1510](https://github.com/whale1510). Independently curated. |
| Format | Python research repository (README in Korean) |
| Requirements | Python 3.11+, an OpenRouter key (Jev 1.14 through OpenRouter's System One route, plus DeepSeek V4 Flash for text to type), an Android emulator with AndroidWorld, and for the lookahead a GPU with your own world-model adapter (`FD_WM_CKPT`). |
| License | No LICENSE file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`bench/providers/base.py`](https://github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/bench/providers/base.py) at the pinned commit. |

## When to use

- You research mobile GUI agents and want a Jev-driven baseline with a world-model lookahead and offline replay.
- Mismatch: if you need a ready-to-use phone assistant; this is an AndroidWorld research setup.

## How it works

`configs/providers.yaml` sends decisions and verifier questions to `typesafe/jev-1.14` through OpenRouter's `/systemone` route with the image opt-in header; `bench/providers/base.py` implements that provider. Jev makes every action decision; the world model only proposes predicted screen changes, and a text model only writes values to type and answers. Integration evidence: [`bench/providers/base.py`](https://github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/bench/providers/base.py).

## Get started

Install the requirements, add your keys, and check the Jev provider before running AndroidWorld.

```sh
git clone https://github.com/whale1510/jev_worldmodel
cd jev_worldmodel
pip install -r requirements.txt
cp .env.example .env              # OPENROUTER_API_KEY, FD_WM_CKPT
python -m bench ping openrouter_jev114_img
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Results: [github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/RESULTS.md](https://github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/RESULTS.md)
- Pipeline: [github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/PIPELINE.md](https://github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/PIPELINE.md)
- Offline replay: [github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/OFFLINE_REPLAY.md](https://github.com/whale1510/jev_worldmodel/blob/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab/docs/OFFLINE_REPLAY.md)

## Limits and data handling

Single runs per configuration, reported by the author and not re-run here; the gap between configurations is small. The world-model adapter used for the reported runs is not published in the repository. Screens (including screenshots for the world model) go to OpenRouter and TypeSafe. No LICENSE file, so no open-source license is granted. Created 2026-12-16.

## Review and maintenance

Reviewed **2026-12-16** (Europe/Sofia) at [commit fc0c3e95222a](https://github.com/whale1510/jev_worldmodel/tree/fc0c3e95222a9db8cafdeb7b16fadfffff4db9ab). Inspected the README, repository root (no LICENSE file), `configs/providers.yaml` and `bench/providers/base.py` at the pinned commit; nothing was run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
