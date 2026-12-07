# proof-screen-jev by WSongMath (an unofficial Claude plugin that has Jev screen math proof strategies, with a 103-item public benchmark)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A small Claude plugin (a standard-library Python MCP server) whose tools ask Jev whether a proof approach is feasible, what kind of gap it has, how rigorous it is, and whether individual quoted steps are correct; it can also compare two to six approaches. A public 103-item benchmark (52 valid, 51 flawed approaches, including pairs that differ by one wrong step) reports 0.93 accuracy and 0.997 AUROC with `jev-latest` on 2026-12-07, with whole-approach screening missing some single wrong steps. The README says outputs are a first-pass signal, not a proof or verification. Docs in English, Chinese, Japanese and Korean.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/WSongMath/proof-screen-jev) |
| Maintainer | [WSongMath](https://github.com/WSongMath). Independently curated. |
| Format | Claude plugin (Python MCP server) + benchmark |
| Requirements | Claude Code or another MCP client, Python 3, and an API endpoint that serves Jev on an OpenAI-style `/decisions` route (`JEV_BASE_URL`, `JEV_API_KEY`). |
| License | [MIT](https://github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugin/jev-judge/server/jev_server.py`](https://github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/plugin/jev-judge/server/jev_server.py) at the pinned commit. |

## When to use

- Mathematicians and students who want a fast first-pass screen of proof strategies before spending time on them.
- Mismatch: proof verification; use a proof assistant for that.

## How it works

`plugin/jev-judge/server/jev_server.py` posts typed questions to `{JEV_BASE_URL}/decisions` with model `jev-latest` by default, retrying on 429/5xx; `benchmark/run_benchmark.py` and `benchmark/analyze.py` produce the published results. Integration evidence: [`plugin/jev-judge/server/jev_server.py`](https://github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/plugin/jev-judge/server/jev_server.py).

## Get started

Install the plugin in Claude, put your endpoint and key in `~/.jev-judge/jev.env`, then call `ask_jev` or `check_steps` on a proof approach.

```sh
git clone https://github.com/WSongMath/proof-screen-jev.git
mkdir -p ~/.jev-judge && cp proof-screen-jev/.env.example ~/.jev-judge/jev.env   # set JEV_BASE_URL, JEV_API_KEY
# add proof-screen-jev/plugin as a Claude plugin, then ask Claude to run check_steps on your proof
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark runner: [github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/benchmark/run_benchmark.py](https://github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/benchmark/run_benchmark.py)
- Citation: [github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/CITATION.cff](https://github.com/WSongMath/proof-screen-jev/blob/3cfd129becd32ce7721f986296b74567a18f073c/CITATION.cff)

## Limits and data handling

Problems and proof text go to whichever provider you configure. The benchmark items were each sent once on one date. Unofficial, not affiliated with TypeSafe.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 3cfd129becd3](https://github.com/WSongMath/proof-screen-jev/tree/3cfd129becd32ce7721f986296b74567a18f073c). Inspected the README, LICENSE and `plugin/jev-judge/server/jev_server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
