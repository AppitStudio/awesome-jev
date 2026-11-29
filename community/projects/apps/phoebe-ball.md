# Phoebe Ball by Skanda (tiny Hacksgiving game: an LLM asks weird questions, Jev rates your answer 0–10)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Small Hacksgiving 2026 game server: a MiMo model asks one whimsical question at a time and Jev rates the player's answer from 0 to 10 "in Phoebe's taste" through the Sprites TypeSafe connector. One FastAPI file plus a static page; the repository has no README text.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/saiskandadotin/phoebe_ball_hacksgiving) |
| Tags | `Source available` · `Free source build` |
| Product homepage | [Repository README](https://github.com/saiskandadotin/phoebe_ball_hacksgiving#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on a Fly.io Sprite with Xiaomi MiMo and TypeSafe connectors. Checked 2026-11-29. |
| Jev evidence | [`server.py`](https://github.com/saiskandadotin/phoebe_ball_hacksgiving/blob/1054b3ea3de9610911252e20833f524c582c2049/server.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Skanda](https://github.com/saiskandadotin). Independently curated. |
| Format | Python (FastAPI) + static HTML |
| Platform and availability | Web page served by a FastAPI app on a Fly.io Sprite. |
| Jev's role | Jev scores each answer; the LLM only writes the questions. |
| Requirements | Python, a Fly.io Sprite with TypeSafe and a MiMo-compatible connector. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Hackers looking for a minimal example of Jev scoring free-text answers.
- Mismatch: anything beyond a toy; it is a four-file game.

## How it works

`server.py` posts the question and answer to `/v1/systemone` through the Sprites TypeSafe gateway with model `jev-latest` and shows the score. Integration evidence: [`server.py`](https://github.com/saiskandadotin/phoebe_ball_hacksgiving/blob/1054b3ea3de9610911252e20833f524c582c2049/server.py).

## Get started

Install the requirements and run the FastAPI server on a Sprite with the connectors configured.

```sh
git clone https://github.com/saiskandadotin/phoebe_ball_hacksgiving && cd phoebe_ball_hacksgiving
pip install -r requirements.txt
uvicorn server:app
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Server: [github.com/saiskandadotin/phoebe_ball_hacksgiving/blob/main/server.py](https://github.com/saiskandadotin/phoebe_ball_hacksgiving/blob/main/server.py)

## Limits and data handling

Answers go to TypeSafe and the question model. The gateway URLs in the code are tied to the author's Sprite connectors. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 1054b3ea3de9](https://github.com/saiskandadotin/phoebe_ball_hacksgiving/tree/1054b3ea3de9610911252e20833f524c582c2049). Inspected `server.py` and `static/index.html` at the pinned commit (the README is empty); no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
