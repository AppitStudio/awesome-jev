# JEV Sentinel by Jev Engineering (plan-first installer that adds one shared security evaluator to nine coding-agent harnesses; Jev assesses risky events while the host keeps authorization)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Local, plan-first installer for OpenClaw, Hermes, OpenCode, Codex, Claude Code, Pi, Gemini CLI, Cursor and GitHub Copilot CLI that wires each harness's native hooks to a shared security evaluator. Local rules run first; when remote checks are explicitly allowed, Jev answers typed risk questions about the event and the result is advisory, so authorization stays with the host harness. It starts in local shadow mode, and installation performs no downloads, listeners or paid model calls. The README calls it a reference implementation: tests cover the code, installer and simulated host contracts, not deployment in every real harness, Jev detection accuracy or jailbreak resistance.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Jev-Engineering/jev-sentinel) |
| Maintainer | [Jev Engineering (CompleteTech LLC)](https://github.com/Jev-Engineering). Independently curated. |
| Format | Python 3.10+ installer and evaluator (standard library) |
| Requirements | Python 3.10+ and the target harness's own runtime; a TypeSafe API key and `JEV_SENTINEL_ALLOW_REMOTE=1` for live Jev checks. |
| License | [MIT](https://github.com/Jev-Engineering/jev-sentinel/blob/46e08b7de5052504b956764a419bf558f7255616/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev_sentinel/core.py`](https://github.com/Jev-Engineering/jev-sentinel/blob/46e08b7de5052504b956764a419bf558f7255616/jev_sentinel/core.py) at the pinned commit. |

## When to use

- Teams running several coding-agent harnesses who want one consistent, auditable risk check on tool events.
- Mismatch: a sandbox or a guarantee against jailbreaks; the README says neither is established.

## How it works

`jev_sentinel/core.py` posts the event summary and typed questions to `https://api.typesafe.ai/v1/systemone` with a pinned `jev-1.13.0` model, rejects replies whose reported model does not match the pin, and keeps content, arguments and credentials out of the audit log. Integration evidence: [`jev_sentinel/core.py`](https://github.com/Jev-Engineering/jev-sentinel/blob/46e08b7de5052504b956764a419bf558f7255616/jev_sentinel/core.py).

## Get started

Preview the detected harnesses first (writes nothing), then apply; the install begins in shadow mode.

```sh
git clone https://github.com/Jev-Engineering/jev-sentinel && cd jev-sentinel
python install.py            # preview only
python install.py --apply    # install into detected harnesses (shadow mode)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Operations guide: [github.com/Jev-Engineering/jev-sentinel/blob/main/docs/OPERATIONS.md](https://github.com/Jev-Engineering/jev-sentinel/blob/main/docs/OPERATIONS.md)

## Limits and data handling

With remote checks enabled, event summaries go to TypeSafe; the audit log stores no content, paths or credentials. Reference implementation, not tested inside every real harness.

## Review and maintenance

Reviewed **2026-12-01** (Europe/Sofia) at [commit 46e08b7de505](https://github.com/Jev-Engineering/jev-sentinel/tree/46e08b7de5052504b956764a419bf558f7255616). Inspected the README, LICENSE and `jev_sentinel/core.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
