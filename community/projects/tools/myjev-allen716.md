# MyJev by allen716 (Java and Python teaching project for Jev as an agent decision layer)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A Chinese-language tutorial repository with matching Java (Spring Boot 4) and Python (standard library only) versions of four agent scenarios: model routing, a tool-risk guardrail, a five-step order-support flow with output checks, and a batch evaluation gate. Both run in mock mode without an API key and have a local web console that shows probabilities and blocks. A LangChain middleware example is included.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/allen716/MyJev) |
| Maintainer | [allen716](https://github.com/allen716). Independently curated. |
| Format | Tutorial code (Java 21 / Spring Boot 4 and Python 3.10+) |
| Requirements | Python 3.10+ or Java 21; `JEV_MODE=live` and `TYPESAFE_API_KEY` only for real calls. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`python-jev/jev_demo/jev/client.py`](https://github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/jev_demo/jev/client.py) at the pinned commit. |

## When to use

- Java or Python developers learning where a decision model fits in an agent loop (routing, guardrails, eval gates) with runnable code on both stacks.
- Mismatch: production use; it's a teaching project, and the default mock mode returns scripted probabilities rather than real Jev output.

## How it works

`python-jev/jev_demo/jev/client.py` has a mock client and an `HttpJevClient` that posts to `api.typesafe.ai/v1/systemone` with `jev-latest`; the router, guardrail, service and eval modules in `jev_demo/agent/` turn the probabilities into routing, allow/block and pass/fail decisions. The Java version mirrors them under `java-spring-boot/`. Integration evidence: [`python-jev/jev_demo/jev/client.py`](https://github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/jev_demo/jev/client.py).

## Get started

Run the Python scenarios and console in mock mode, then switch to the live API.

```sh
git clone https://github.com/allen716/MyJev.git && cd MyJev/python-jev
python3 -m unittest discover -s tests -v
python3 run.py   # http://127.0.0.1:8000
JEV_MODE=live TYPESAFE_API_KEY=... python3 run.py
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Scenario overview: [github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/README.md](https://github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/README.md)
- Python agent scenarios: [github.com/allen716/MyJev/tree/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/jev_demo/agent](https://github.com/allen716/MyJev/tree/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/jev_demo/agent)
- LangChain middleware example: [github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/langchain_middleware_example.py](https://github.com/allen716/MyJev/blob/d26091d94c38e21ae04fe6b21ac74f0e1abd5258/python-jev/langchain_middleware_example.py)

## Limits and data handling

No licence file on the reviewed commit (all rights reserved by default; reuse terms unclear). Mock mode makes no network calls; live mode sends scenario text to TypeSafe. Docs are in Chinese. Created 2026-12-13.

## Review and maintenance

Reviewed **2026-12-13** (Europe/Sofia) at [commit d26091d94c38](https://github.com/allen716/MyJev/tree/d26091d94c38e21ae04fe6b21ac74f0e1abd5258). Inspected the README, the repository root (no licence file) and `python-jev/jev_demo/jev/client.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
