# OpenInference TypeSafe instrumentation by Arize (OpenTelemetry DECISION spans for every Jev call, in Python and JavaScript)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Auto-instrumentation packages for the official TypeSafe SDKs: each `system_one` / `systemOne` call becomes one OpenInference `DECISION` span with the request and answers as JSON, the requested and resolved model, and token usage recorded under `decision.*` so decision calls are not priced as LLM usage. Spans go to any OpenTelemetry collector such as Arize Phoenix; inputs and outputs can be masked with `TraceConfig`. Python `openinference-instrumentation-typesafe` 0.1.17 and npm `@arizeai/openinference-instrumentation-typesafe` 0.4.11 (works in browser and Electron bundles).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-typesafe) |
| Maintainer | [Arize AI (Arize-ai)](https://github.com/Arize-ai). Built by @cephalization per the X post. Independently curated. |
| Format | Python and npm packages (OpenTelemetry instrumentation) |
| Requirements | Python with `typesafe-sdk>=0.6.0`, or Node.js 20+ / a browser bundle with `@typesafe-ai/sdk`; an OpenTelemetry exporter or collector (for example Phoenix). |
| License | [Apache-2.0](https://github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. Discovered via X ([post](https://x.com/ArizePhoenix/status/2130795422004518995)). |
| Jev evidence | [`python/instrumentation/openinference-instrumentation-typesafe/src/openinference/instrumentation/typesafe/_wrappers.py`](https://github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe/src/openinference/instrumentation/typesafe/_wrappers.py) at the pinned commit. |

## When to use

- Apps already using OpenTelemetry or Phoenix that want Jev decisions, models and token usage traced next to their LLM calls.
- Mismatch: you need traces of `client.models.list()` (not instrumented) or a hosted tracing service without OpenTelemetry.

## How it works

`_wrappers.py` wraps `TypeSafeClient.system_one` and `AsyncTypeSafeClient.system_one` (the JS package patches `TypeSafeClient.systemOne` in `src/instrumentation.ts`) and records each request and response as a `DECISION` span; it does not change the call. Integration evidence: [`python/instrumentation/openinference-instrumentation-typesafe/src/openinference/instrumentation/typesafe/_wrappers.py`](https://github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe/src/openinference/instrumentation/typesafe/_wrappers.py).

## Get started

Install the instrumentor next to the SDK and register it with your tracer provider before making Jev calls.

```sh
pip install openinference-instrumentation-typesafe typesafe-sdk arize-phoenix opentelemetry-sdk opentelemetry-exporter-otlp
# or: npm install @arizeai/openinference-instrumentation-typesafe @typesafe-ai/sdk
# then: TypeSafeAIInstrumentor().instrument(tracer_provider=tracer_provider)
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Python README: [github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe/README.md](https://github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe/README.md)
- JS README: [github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/js/packages/openinference-instrumentation-typesafe/README.md](https://github.com/Arize-ai/openinference/blob/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/js/packages/openinference-instrumentation-typesafe/README.md)
- Phoenix web-app example: [openinf.dev/news/js-web-apps.html](https://openinf.dev/news/js-web-apps.html)

## Limits and data handling

Spans contain the full request state and answers unless you set `hide_inputs` / `hide_outputs`; send them only to a collector you trust. The JS README links Arize AX with UTM parameters; this catalog links the source instead.

## Review and maintenance

Reviewed **2026-12-10** (Europe/Sofia) at [commit 525cc9a1be9f](https://github.com/Arize-ai/openinference/tree/525cc9a1be9f6a1fc4db9bd4447200dc5588592c/python/instrumentation/openinference-instrumentation-typesafe). Inspected both package READMEs and changelogs, the Python package LICENSE and `_wrappers.py` at the pinned monorepo commit, and checked the PyPI and npm versions; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
