# Vi-Guard by int-wc (outbound proxy guard where local rules and Jev decide whether an AI agent's write request may go through)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A mitmproxy-based guard for the outbound HTTP traffic of AI agents (for example authorised security-testing agents): local rules block deletes, money movement, external outreach and credential changes, and requests the rules do not settle get three Jev questions (does it delete or change existing data, is it an RCE attempt, how wide is the impact) before the guard forwards or returns 403. A dashboard shows every decision with its reasons. Chinese documentation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/int-wc/Vi-Guard) |
| Maintainer | [int-wc](https://github.com/int-wc). Independently curated. |
| Format | Python mitmproxy addon + local web dashboard |
| Requirements | Python 3, mitmproxy, a TypeSafe API key; the target program must trust the mitmproxy CA and use the guard as its HTTP(S) proxy. |
| License | [MIT](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`core/guard.py`](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/core/guard.py) at the pinned commit. |

## When to use

- Putting a fail-closed brake on what an autonomous agent may write to systems it is allowed to touch, with an audit trail of every block.
- Mismatch: a general network firewall or production WAF; the README describes an audit-first guard and its rules are tuned to its own scope files.

## How it works

`core/guard.py` runs the rule layer (`core/guard_rules.py`, `core/guard_semantic.py`) and, for writes it cannot settle, posts the request summary to TypeSafe's `/v1/systemone` (`jev-latest` by default) through a pooled connection; both layers are combined into block, allow-with-note or allow. If Jev is unreachable, reads pass and writes fail closed. `core/mitm_guard.py` is the mitmproxy hook and `ui/server.py` serves the audit dashboard. Integration evidence: [`core/guard.py`](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/core/guard.py).

## Get started

Install the requirements, copy the scope example, export the Jev settings, start mitmdump with the addon, and point the agent at the proxy.

```sh
git clone https://github.com/int-wc/Vi-Guard.git && cd Vi-Guard
pip install -r requirements.txt
cp examples/scopes.example.json scopes.json   # only domains you are authorised for
export JEV_API_KEY=<your-typesafe-key>
mitmdump -q --listen-port 9200 -s core/mitm_guard.py
python3 ui/server.py   # dashboard on :8789
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Architecture notes: [github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/docs/ARCHITECTURE.md](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/docs/ARCHITECTURE.md)
- 25-case self-test probe: [github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/probes/local_probe.py](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/probes/local_probe.py)
- Offline tests: [github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/tests/test_guard_updates.py](https://github.com/int-wc/Vi-Guard/blob/fe08a6838e570da7a75e058bff2028d7c5387ff4/tests/test_guard_updates.py)

## Limits and data handling

Request paths, methods and payload excerpts that reach the semantic layer go to TypeSafe. The README's example disables upstream TLS verification (`ssl_insecure=true`) and routes Jev calls through a local egress proxy (`JEV_PROXY`); review both before use. The dashboard binds to 0.0.0.0 by default. Chinese UI and docs.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit fe08a6838e57](https://github.com/int-wc/Vi-Guard/tree/fe08a6838e570da7a75e058bff2028d7c5387ff4). Inspected the README, LICENSE and `core/guard.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
