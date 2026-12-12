# Jev Voice Agent by wekalop (speech-to-speech telecom support agent where Jev routes every turn and an LLM only writes the reply)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A real-time, speech-to-speech customer-service agent for Nabda, a fictional Egyptian telecom. Jev (`jev-1.14.0`) scores every caller turn (intent, sentiment, urgency, needs a human, needs the account, answerable from the knowledge base); code enforces identity checks, knowledge loading, refusals and hand-offs; Qwen on Groq writes at most three spoken sentences. Ships a Python/Pipecat version and a Cloudflare Workers version, plus a decision benchmark against an LLM classifier. A separate project from the IT-service-desk jev-voice-agent already listed.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wekalop/jev-voice-agent) |
| Maintainer | [wekalop](https://github.com/wekalop). Independently curated. |
| Format | Python (Pipecat, FastAPI) + Cloudflare Workers reference project |
| Requirements | Python with `requirements.txt`; TypeSafe, Groq and Cartesia API keys for live calls (tests use local stand-ins, no keys). |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`voice_agent/agent/jev.py`](https://github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/agent/jev.py) at the pinned commit. |

## When to use

- Studying a voice-agent split where a decision model routes and gates each turn and the LLM only phrases the answer.
- Mismatch: production support (the agent has no tools yet and uses fictional data) or unlicensed reuse.

## How it works

`voice_agent/agent/jev.py` is an async client for `POST /v1/systemone` with backoff on 429/529; `voice_agent/agent/decisions.py` defines the per-turn questions and `voice_agent/agent/turn.py` applies the code-side rules. Integration evidence: [`voice_agent/agent/jev.py`](https://github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/agent/jev.py).

## Get started

Copy `voice_agent/.env.example` to `.env` with your keys, validate them, then start the live server and talk in the browser.

```sh
git clone https://github.com/wekalop/jev-voice-agent.git && cd jev-voice-agent/voice_agent
pip install -r requirements.txt
python -m agent.check && python -m live.server   # http://localhost:7860
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark report: [github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/results/REPORT.md](https://github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/results/REPORT.md)
- Plain-language walkthrough: [github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/PROJECT_EXPLAINED.md](https://github.com/wekalop/jev-voice-agent/blob/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/PROJECT_EXPLAINED.md)
- Workers version: [github.com/wekalop/jev-voice-agent/tree/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/edge](https://github.com/wekalop/jev-voice-agent/tree/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75/voice_agent/edge)

## Limits and data handling

No licence file on the reviewed commit. Caller audio goes to Groq (speech-to-text) and Cartesia (speech), and transcribed turns to TypeSafe and Groq. Benchmark labels were written by the same side as the questions, and the LLM classifier beat Jev on sentiment; the README lists these caveats. Voice cues compare loudness, pitch and rate with the same caller's earlier turns and are not an emotion detector. The hosted demo is password-protected. Customer data is fictional.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia) at [commit ecee92d5d830](https://github.com/wekalop/jev-voice-agent/tree/ecee92d5d8303b95fba5c5fbc3870b88fe3a9d75). Inspected the README, the repository root (no licence file) and `voice_agent/agent/jev.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
