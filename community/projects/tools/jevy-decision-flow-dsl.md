# jevy by Sang Doan (a small, statically checked language for decision flows that mix code rules with Jev questions)

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

A plain-text `.jevy` format that keeps a whole hybrid decision policy in one file: deterministic rules (`deploy_age_min <= 30`) next to typed yes/no, choice and score questions for a system one model, with confidence and margin thresholds. `jevy check` type-checks a flow before it ships, `jevy run` executes it with traces, and `jevy render` draws SVG diagrams. The runtime is provider-agnostic (default OpenRouter model `typesafe/jev-1.14`; OpenAI and Gemini decision adapters and a mock are included), with a TypeScript runtime and a Rust core for WASM, Python and C. Browser playground at sangbox.com/jevy.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sangddn/jevy) |
| Maintainer | [Sang Doan](https://github.com/sangddn). Independently curated. |
| Format | TypeScript runtime + CLI (Node.js 22+), Rust core (WASM, Python, C ABI) |
| Requirements | Node.js 22+ for the CLI; an OpenRouter key (or your own adapter) for live Jev calls; the mock adapter works offline. |
| License | [MIT](https://github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/adapters/openrouter.ts`](https://github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/src/adapters/openrouter.ts) at the pinned commit. |

## When to use

- Teams whose model-plus-rules policies are scattered across prompts, thresholds and if/else branches and want one checkable file.
- Mismatch: free-form LLM generation; jevy covers typed decision questions only.

## How it works

`src/adapters/openrouter.ts` sends each flow's state and questions to OpenRouter with default model `typesafe/jev-1.14` (`src/pricing.ts`); confidence, margin and entropy are computed locally from the returned probabilities so thresholds behave the same across providers. Integration evidence: [`src/adapters/openrouter.ts`](https://github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/src/adapters/openrouter.ts).

## Get started

Build from source and check or run the bundled examples with the mock adapter, or try the browser playground.

```sh
git clone https://github.com/sangddn/jevy.git && cd jevy
npm install && npm run build
npx jevy check examples/pager-router.jevy
npx jevy run examples/pager-router.jevy --input in.json --mock script.json --trace
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Browser playground: [sangbox.com/jevy](https://sangbox.com/jevy)
- Example flow: [github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/examples/pager-router.jevy](https://github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/examples/pager-router.jevy)
- Language reference: [github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/docs/reference.md](https://github.com/sangddn/jevy/blob/30c429cf846dc3b4fa4387725c5373a5a24d1e0e/docs/reference.md)

## Limits and data handling

Flow state goes to whichever provider adapter you configure. The CLI commands above are from the README and were not run on the review host.

## Review and maintenance

Reviewed **2026-12-06** (Europe/Sofia) at [commit 30c429cf846d](https://github.com/sangddn/jevy/tree/30c429cf846dc3b4fa4387725c5373a5a24d1e0e). Inspected the README, LICENSE and `src/adapters/openrouter.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
