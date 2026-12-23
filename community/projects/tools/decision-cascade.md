# decision-cascade

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Local open-source decision engine with typed calibrated Noul/Choice/Score outputs, a cheap-to-strong cascade, and a Jev-compatible `/v1/systemone` HTTP server.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/slavabars/decision-cascade) |
| Maintainer | [slavabars](https://github.com/slavabars). Independently curated. |
| Format | Python self-hosted decision server, CLI, SDK & MCP server (Apache-2.0) |
| Requirements | Python (PyPI package `decision-cascade`), local model weights or Hugging Face packs (`slavabars/decision-cascade-packs`), and optional GPU/CPU resources for local inference. |
| License | [Apache-2.0](https://github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`api/server/systemone.py`](https://github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/api/server/systemone.py) at the pinned commit. |

## When to use

- You want a self-hosted, Jev-compatible `/v1/systemone` server that routes easy decisions to a small local model and escalates uncertain ones to a stronger model.
- You want to experiment with open-source decision packs, calibration, and local MCP/SDK integration without relying solely on a hosted API.

## How it works

The FastAPI server (`api/server/systemone.py`) exposes the `/v1/systemone` contract for `noul`, `choice`, and `score` questions, backed by calibrated local decision packs and a confidence-gated cascade that escalates low-confidence cases to a larger model. Integration evidence: [`api/server/systemone.py`](https://github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/api/server/systemone.py).

## Get started

```sh
pip install decision-cascade
# Or run from checkout with a decision pack:
DECISION_PACK_REPO=slavabars/decision-cascade-packs@v1.5.0 \
  python -m uvicorn api.server.main:app --port 8000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/api/server/systemone.py](https://github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/api/server/systemone.py)
- Project README: [github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/README.md](https://github.com/slavabars/decision-cascade/blob/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4/README.md)

## Limits and data handling

This is an independent open-source System One implementation, not TypeSafe's proprietary Jev weights. Accuracy, latency, and calibration depend on the chosen local model and pack; README benchmarks were not reproduced on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit a5642aeeb292](https://github.com/slavabars/decision-cascade/tree/a5642aeeb2921e49cf6c10b9c732c3ba7db290b4). Inspected the upstream README, license file (`Apache-2.0`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
