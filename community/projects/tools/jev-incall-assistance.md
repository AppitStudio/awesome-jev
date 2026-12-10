# Live in-call assistance with Jev by AmpUp (a reference loop that scores all eight MEDDPICC fields on a live sales-call transcript every two seconds)

[All projects](../README.md) · [Customer feedback and marketing](README.md#customer-feedback-and-marketing)

An MIT reference implementation from the AmpUp team, not a standalone product: every two seconds, if the transcript changed, it sends the whole call plus a fixed question map to Jev in one request and paints a local dashboard with a label, per-label probabilities, confidence and overall coverage. MEDDPICC is the worked example (eight fields × unknown, supported, contradicted), with BANT and sentiment maps included; transcripts come in through Recall (Google Meet), webhook or WebSocket adapters. AmpUp's write-up puts a 30-minute call at about $0.17.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/A79-ai/jev-incall-assistance) |
| Maintainer | [A79-ai](https://github.com/A79-ai) (AmpUp). Independently curated. |
| Format | Python package + CLI and local dashboard |
| Requirements | Python 3.11+ and a TypeSafe key (no offline mode); a transcript source and a speaker role map for your own calls. |
| License | [MIT](https://github.com/A79-ai/jev-incall-assistance/blob/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. The AmpUp blog is a vendor write-up. Discovered via X ([post](https://x.com/rahulbmv/status/2130803298483712083)). |
| Jev evidence | [`src/jev_incall/client.py`](https://github.com/A79-ai/jev-incall-assistance/blob/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a/src/jev_incall/client.py) at the pinned commit. |

## When to use

- Sales, support or coaching tools that need live structured cues (qualification gaps, sentiment) from a running transcript.
- Mismatch: speech-to-text or call recording; it starts from text and does not join calls itself.

## How it works

`src/jev_incall/client.py` posts `{model, state, questions}` to `https://api.typesafe.ai/v1/systemone`; the engine keeps one evaluation in flight per meeting, always scores the latest snapshot and skips unchanged transcripts. Integration evidence: [`src/jev_incall/client.py`](https://github.com/A79-ai/jev-incall-assistance/blob/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a/src/jev_incall/client.py).

## Get started

Install, add a key and score the bundled sample call; `--dry-run` prints the exact request without a key.

```sh
git clone https://github.com/A79-ai/jev-incall-assistance
cd jev-incall-assistance && python -m pip install -e .
jev-incall evaluate examples/snapshot.json --dry-run
export TYPESAFE_API_KEY=... && jev-incall serve
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- AmpUp write-up: [www.ampup.ai/blog/live-in-call-assistance-jev-meddpicc](https://www.ampup.ai/blog/live-in-call-assistance-jev-meddpicc)
- Cost notes: [github.com/A79-ai/jev-incall-assistance/blob/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a/docs/cost.md](https://github.com/A79-ai/jev-incall-assistance/blob/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a/docs/cost.md)

## Limits and data handling

The full transcript is sent to TypeSafe on every changed tick; get consent for call recording and transcription. Cost figures are the maintainer's estimate. Last code change 2026-09-22.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 8b9a381bfda4](https://github.com/A79-ai/jev-incall-assistance/tree/8b9a381bfda4ee1cd742c0a1bf1ed025b0cf438a). Inspected the README, LICENSE and `src/jev_incall/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
