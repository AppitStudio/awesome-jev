# Huaxia 2048 Jev (华夏帝王谱 2048)

[All projects](../README.md) · [Games and simulation](README.md#games-and-simulation)

15-tier Chinese Emperor 2048 game (Chinese README) that compares TypeSafe Jev (`/v1/systemone`) side by side against a local 65536-LUT Bitboard Expectimax solver and an OpenAI-compatible LLM.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ShellMonster/huaxia-2048-jev) |
| Maintainer | [ShellMonster](https://github.com/ShellMonster). Independently curated. |
| Format | HTML/JS web app + Python local proxy (Chinese docs, MIT) |
| Requirements | Any modern browser for the local Expectimax mode (hosted on GitHub Pages); Python 3 (`server.py`) and a TypeSafe API key (or compatible `/v1/systemone` endpoint) to run the Jev player locally without CORS issues. |
| License | [MIT](https://github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`server.py`](https://github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/server.py) at the pinned commit. |

## When to use

- You want an interactive visual benchmark comparing TypeSafe Jev's calibrated 4-direction probabilities and latency against classical tree search (Expectimax) and chat LLMs on 2048.
- You want a minimal two-file (`index.html` + `server.py`) browser demo calling `/v1/systemone`.

## How it works

The browser game renders a 15-tier emperor-themed 2048 board and lets you switch between a zero-dependency local Expectimax solver, a Jev player that requests directional `choice` probabilities via `server.py` (`/v1/systemone`), and an OpenAI-compatible chat LLM, displaying live probability distributions, confidence, latency, and token usage. Integration evidence: [`server.py`](https://github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/server.py).

## Get started

```sh
git clone https://github.com/ShellMonster/huaxia-2048-jev.git
cd huaxia-2048-jev
python3 server.py
# Open http://127.0.0.1:8765
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/server.py](https://github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/server.py)
- Project README: [github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/README.md](https://github.com/ShellMonster/huaxia-2048-jev/blob/9557392b0c99995e02c201b72db5bebe3a52eaf9/README.md)

## Limits and data handling

README and UI are in Chinese. Playing in Jev or LLM mode sends board state to the configured endpoint and incurs API charges per move; the local Expectimax mode runs offline. Not executed on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 9557392b0c99](https://github.com/ShellMonster/huaxia-2048-jev/tree/9557392b0c99995e02c201b72db5bebe3a52eaf9). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
