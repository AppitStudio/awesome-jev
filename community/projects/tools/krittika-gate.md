# krittika-gate

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Zero-dependency Python runtime enforcement gate for autonomous PR and MCP agent loops combining deterministic AST/injection checks with optional TypeSafe Jev (`/v1/systemone`) triage.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/somuai/krittika-gate) |
| Maintainer | [somuai](https://github.com/somuai). Independently curated. |
| Format | Python stdlib CLI & PR enforcement gate (MIT) |
| Requirements | Python 3.9+ (zero third-party runtime dependencies); a TypeSafe API key (or compatible `/v1/systemone` endpoint) for the Jev triage stage. |
| License | [MIT](https://github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/krittika_gate/systemone.py`](https://github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/src/krittika_gate/systemone.py) at the pinned commit. |

## When to use

- You run autonomous PR or MCP coding-agent loops and want a fail-closed readiness gate combining deterministic AST/de-obfuscation checks with Jev semantic triage.
- You want a stdlib-only Python `/v1/systemone` client integrated into repo policy checks.

## How it works

Deterministic checks run first (pre-clone repo triage, NFKC/Base64/URL injection de-obfuscation, negative-proof TDD checks, and AST security-sink analysis), and `src/krittika_gate/systemone.py` calls TypeSafe Jev (`/v1/systemone`) for typed `noul`, `choice`, and `score` policy judgments. Integration evidence: [`src/krittika_gate/systemone.py`](https://github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/src/krittika_gate/systemone.py).

## Get started

```sh
git clone https://github.com/somuai/krittika-gate.git
cd krittika-gate
uv venv .venv
uv pip install --python .venv/bin/python -e ".[dev]"
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/src/krittika_gate/systemone.py](https://github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/src/krittika_gate/systemone.py)
- Project README: [github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/README.md](https://github.com/somuai/krittika-gate/blob/cc4148025e572496c75d2bda38dc963cbf10612d/README.md)

## Limits and data handling

When Jev checks are enabled, repository/PR snippets are sent to the configured `/v1/systemone` endpoint and may incur charges. Author benchmarks and CI checks were not reproduced on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit cc4148025e57](https://github.com/somuai/krittika-gate/tree/cc4148025e572496c75d2bda38dc963cbf10612d). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
