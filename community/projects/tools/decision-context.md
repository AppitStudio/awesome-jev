# decision-context

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Standalone context assembly, deterministic state packing, confidence-gated routing, 2-stage escalation, and offline threshold replay for System One decision models (Jev, Clef, gateways) in Go, TypeScript, Python, and Rust.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/zerolith-inc/decision-context) |
| Maintainer | [zerolith-inc](https://github.com/zerolith-inc). Independently curated. |
| Format | Multi-language SDKs (Go, TypeScript, Python, Rust; MIT) |
| Requirements | Go, Node.js/TypeScript, Python, or Rust depending on the chosen SDK; a TypeSafe API key or gateway/Clef credentials for live calls. |
| License | [MIT](https://github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`go/adapter_systemone.go`](https://github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/go/adapter_systemone.go) at the pinned commit. |

## When to use

- You need consistent state packing (priority-ordered deduplication and code-point budgeting) and confidence routing across Go, TypeScript, Python, or Rust services calling Jev.
- You want to replay recorded decision traces offline to tune accept/reject/escalate thresholds without re-calling the API.

## How it works

All four SDKs implement a shared canonical specification and conformance suite: they pack context into a budgeted `state`, call System One endpoints (`go/adapter_systemone.go` and language equivalents for TypeSafe, Vercel, OpenRouter, OrcaRouter, or Clef) for batched `noul`/`choice`/`score` questions, route on configurable confidence thresholds, and emit ZDR-friendly traces for offline `replay()`. Integration evidence: [`go/adapter_systemone.go`](https://github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/go/adapter_systemone.go).

## Get started

```sh
git clone https://github.com/zerolith-inc/decision-context.git
cd decision-context
# See go/, ts/, py/, or rust/ subdirectories for language-specific setup
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Jev integration: [github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/go/adapter_systemone.go](https://github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/go/adapter_systemone.go)
- Project README: [github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/README.md](https://github.com/zerolith-inc/decision-context/blob/4afad022f9fb999002bfe4acc245551b0d31dcf2/README.md)

## Limits and data handling

Live adapter calls send packed `state` to the configured System One provider and may incur charges. Cross-language conformance and runtime behavior were not executed on the review host.

## Review and maintenance

Reviewed **2026-12-23** (Europe/Sofia) at [commit 4afad022f9fb](https://github.com/zerolith-inc/decision-context/tree/4afad022f9fb999002bfe4acc245551b0d31dcf2). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
