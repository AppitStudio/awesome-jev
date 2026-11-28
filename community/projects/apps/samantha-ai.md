# Samantha AI by Ricky Macharm (voice-first language-learning companion; Jev triages uploaded material before Gemini builds lessons)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Her-inspired language tutor built on the Gemini Live API with a Three.js interface. Upload a textbook PDF, YouTube video, transcript or article; Jev (optional) triages the source type, drops sponsor segments and noise, ranks segments for your CEFR level and weak spots, and fast-paths clean passages, after which Gemini Flash builds concepts and oral drills. Teaching, shadowing, grammar drills and Anki-style flashcards run in one split workspace.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/theAfricanQuant/samantha_ai) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Product homepage](https://www.sisengai.com/samantha_ai/) |
| Pricing and access | Free source build (local FastAPI + React); you supply a Gemini key, and optionally a TypeSafe or OpenRouter key for Jev. The homepage is an interactive UI guide, not a hosted app. Checked 2026-11-29. |
| Jev evidence | [`backend/samantha_lang/jev.py`](https://github.com/theAfricanQuant/samantha_ai/blob/cd04be58d27f4b0bb8c15be829d9bd9975d765f7/backend/samantha_lang/jev.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Ricky Macharm](https://github.com/theAfricanQuant). Independently curated. |
| Format | Python (FastAPI) + React web app |
| Platform and availability | Local web app (FastAPI + SQLite backend, React 19 frontend). |
| Jev's role | Optional System-1 layer: Jev scores and selects material segments in about 190 ms before the Gemini System-2 step; without a key the app skips it. |
| Requirements | Python with uv, Node.js, a Gemini API key; a TypeSafe or OpenRouter key to enable Jev. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Self-learners who want a voice tutor that works from their own textbooks and videos.
- Mismatch: a hosted service; it runs locally from source.

## How it works

`backend/samantha_lang/jev.py` calls `https://api.typesafe.ai/v1/systemone` (or OpenRouter decisions) with model `jev-latest` to triage and rank segments; tests mock the endpoint. Integration evidence: [`backend/samantha_lang/jev.py`](https://github.com/theAfricanQuant/samantha_ai/blob/cd04be58d27f4b0bb8c15be829d9bd9975d765f7/backend/samantha_lang/jev.py).

## Get started

Copy `.env.example`, add your keys, and run the start script.

```sh
git clone https://github.com/theAfricanQuant/samantha_ai && cd samantha_ai
cp .env.example .env   # GEMINI_API_KEY, optional TYPESAFE_API_KEY
./start.sh
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Interactive UI guide: [www.sisengai.com/samantha_ai/](https://www.sisengai.com/samantha_ai/)

## Limits and data handling

Uploaded material goes to Gemini and, when enabled, to TypeSafe or OpenRouter. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit cd04be58d27f](https://github.com/theAfricanQuant/samantha_ai/tree/cd04be58d27f4b0bb8c15be829d9bd9975d765f7). Inspected the README, `.env.example` and `backend/samantha_lang/jev.py` at the pinned commit and confirmed the guide page loads (HTTP 200); licence rechecked: still no licence file. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
