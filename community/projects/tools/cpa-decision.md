# cpa-decision by abix5 (CLIProxyAPI plugin that serves Jev and other System One decision models through the proxy with usage stats)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Native plugin for CLIProxyAPI v8 that serves System One decision models such as Jev, Perplexity Decider and Cloudflare Clef through the proxy: the upstream key stays on the proxy, clients use their normal CLIProxyAPI key, and every call lands in CLIProxyAPI's usage statistics. It claims only requests for configured decision models that carry `questions`, never touches chat requests, keeps upstream error codes and never fails over to a different decision model. Includes a small benchmark script for decision models on software-task tiers.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/abix5/cpa-decision) |
| Maintainer | [abix5](https://github.com/abix5). Independently curated. |
| Format | Go plugin for CLIProxyAPI v8 (.so) |
| Requirements | A CLIProxyAPI v8 host, Docker for the build, and an upstream System One key (OpenRouter by default, or TypeSafe). |
| License | [MIT](https://github.com/abix5/cpa-decision/blob/a3fce54f294aaf8ebf31c3aab2c3b6037cc90ca2/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`plugin.go`](https://github.com/abix5/cpa-decision/blob/a3fce54f294aaf8ebf31c3aab2c3b6037cc90ca2/plugin.go) at the pinned commit. |

## When to use

- Teams already running CLIProxyAPI who want Jev calls behind the same keys and usage stats.
- Mismatch: anyone not using CLIProxyAPI.

## How it works

`plugin.go` forwards System One request bodies for configured models to the upstream endpoint (default OpenRouter `/api/v1/systemone`; any System One endpoint can be set) and passes the response back unchanged. Integration evidence: [`plugin.go`](https://github.com/abix5/cpa-decision/blob/a3fce54f294aaf8ebf31c3aab2c3b6037cc90ca2/plugin.go).

## Get started

Build the plugin, copy it into CLIProxyAPI's plugins folder and add the `decision` block to the config.

```sh
git clone https://github.com/abix5/cpa-decision && cd cpa-decision
make build   # vet + tests + decision.so
cp decision.so /path/to/CLIProxyAPI/plugins/decision-v0.2.0.so
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Benchmark script: [github.com/abix5/cpa-decision/blob/main/bench/so-bench.py](https://github.com/abix5/cpa-decision/blob/main/bench/so-bench.py)

## Limits and data handling

Decision requests pass through your proxy to the configured upstream. The README benchmark covers Perplexity and AntDigital decision models on OpenRouter's free tier, not Jev.

## Review and maintenance

Reviewed **2026-11-30** (Europe/Sofia) at [commit a3fce54f294a](https://github.com/abix5/cpa-decision/tree/a3fce54f294aaf8ebf31c3aab2c3b6037cc90ca2). Inspected the README, LICENSE and `plugin.go` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
