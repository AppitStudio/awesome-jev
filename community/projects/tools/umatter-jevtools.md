# jevtools by Ulrich Matter (tool calling where Jev picks the tool and elects every argument from candidates your code builds)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Python library for assistants and agents that work over an app's own data (contacts, accounts, tickets, deals, files). For each tool parameter, code builds a finite pool of candidates from the user's words, your registries and closed sets; Jev picks the tool and elects one candidate per argument in a single fan-out request, so a call can never contain a recipient, ID or amount that is not in the user's words or your data. The answers compose into a call confidence, and a risk-tiered policy decides whether to execute, confirm, clarify, escalate, abstain or refuse, with a replayable trace. Alpha (v0.5.0 release published 2026-12-10, adding stored and signed decision traces for `jevtools serve`, typed errors and durable paused runs); not on PyPI yet.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/umatter/jevtools) |
| Maintainer | [Ulrich Matter (umatter)](https://github.com/umatter). Independently curated. |
| Format | Python library + CLI (`jevtools`, install from GitHub) |
| Requirements | Python 3.10+; a TypeSafe API key (or OpenRouter) for live calls; an offline lexical simulator runs without a key. |
| License | [Apache-2.0](https://github.com/umatter/jevtools/blob/7b92797a240bc15d67098180e568bfdf2e8a089f/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/jevtools/backends/http.py`](https://github.com/umatter/jevtools/blob/7b92797a240bc15d67098180e568bfdf2e8a089f/src/jevtools/backends/http.py) at the pinned commit. |

## When to use

- Assistants over your own records (CRM, inbox, helpdesk, banking) where arguments must come from the user's words or your data.
- Mismatch: open-world arguments such as search queries, code or new prose, or several calls per turn; the README says to use an LLM tool caller for those.

## How it works

`src/jevtools/backends/http.py` posts the fan-out of tool and argument questions to `POST /v1/systemone` on `api.typesafe.ai` (or `~typesafe/jev-latest` through OpenRouter); the rest of the package builds candidate pools, composes confidence and applies the policy. Integration evidence: [`src/jevtools/backends/http.py`](https://github.com/umatter/jevtools/blob/7b92797a240bc15d67098180e568bfdf2e8a089f/src/jevtools/backends/http.py).

## Get started

Install from the GitHub repository and start with the offline simulator before adding a key.

```sh
pip install "jevtools @ git+https://github.com/umatter/jevtools@v0.5.0"
export TYPESAFE_API_KEY=...
# import jevtools as jt  (see the README quickstart)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README benchmarks: [github.com/umatter/jevtools#benchmarks](https://github.com/umatter/jevtools#benchmarks)
- Protocol spec: [github.com/umatter/jevtools/blob/main/docs/SPEC.md](https://github.com/umatter/jevtools/blob/main/docs/SPEC.md)

## Limits and data handling

Conversation text and candidate labels go to TypeSafe or OpenRouter. The README's benchmark (93% on 284 held-out synthetic app-domain cases) is the maintainer's own run; call confidence is not calibrated until you fit a calibrator on your own traffic. The links above are pinned to the v0.5.0 release commit (published 2026-12-10, checked the same day). The package is not on PyPI yet, so install from GitHub.

## Review and maintenance

Reviewed **2026-12-04** (Europe/Sofia) and refreshed **2026-12-10** at [release v0.5.0](https://github.com/umatter/jevtools/tree/7b92797a240bc15d67098180e568bfdf2e8a089f). Inspected the README, LICENSE and `src/jevtools/backends/http.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
