# Invoice PDF sorting demo by Takashi Matsumura (Japanese demo that OCRs scanned PDFs locally and asks Jev whether each one is a complete invoice)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Next.js demo, in Japanese, built to show accounting teams how scanned PDFs can be sorted before anyone reads them: invoice, needs review, not an invoice, or unreadable. Pages are rendered and transcribed by a local vision LLM (llama-server), a regex finds the T+13-digit qualified-invoice registration number and checks its check digit, and Jev answers typed questions about the transcribed text: document type, whether required fields are present, and whether the content looks cut off. Rules combine those answers into the final bucket, and the detail view shows the questions sent to Jev with each option's probability.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Takashi-Matsumura/jev-invoice-demo) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/Takashi-Matsumura/jev-invoice-demo#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; Jev calls are billed to your own TypeSafe account. Checked 2026-12-02. |
| Jev evidence | [`lib/jev.ts`](https://github.com/Takashi-Matsumura/jev-invoice-demo/blob/231db118af399135673d9f12b2226a8f28c11586/lib/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Takashi Matsumura](https://github.com/Takashi-Matsumura). Independently curated. |
| Format | Next.js web app (npm or Docker Compose) |
| Platform and availability | Self-hosted local web app (npm or Docker) with a llama-server on the same machine. |
| Jev's role | Classifies each transcribed PDF: document type, required fields present, content cut off. |
| Requirements | Node.js 20.9+; a vision-capable llama-server (for example Qwen3-VL 8B); a TypeSafe API key. |
| License | [MIT](https://github.com/Takashi-Matsumura/jev-invoice-demo/blob/231db118af399135673d9f12b2226a8f28c11586/LICENSE) |

## When to use

- Teams in Japan explaining or prototyping invoice intake triage with OCR plus typed checks.
- Mismatch: a production accounting system; it is a demo.

## How it works

`lib/jev.ts` posts the transcribed text with typed questions from `lib/invoice-questions.ts` to `https://api.typesafe.ai/v1/systemone` (`jev-latest`); `lib/verdict.ts` turns the answers and the registration-number check into the final bucket. Integration evidence: [`lib/jev.ts`](https://github.com/Takashi-Matsumura/jev-invoice-demo/blob/231db118af399135673d9f12b2226a8f28c11586/lib/jev.ts).

## Get started

Start a vision llama-server, add your TypeSafe key, then run the app and drop PDFs in.

```sh
git clone https://github.com/Takashi-Matsumura/jev-invoice-demo && cd jev-invoice-demo
cp .env.local.example .env.local   # set TYPESAFE_API_KEY
npm install && npm run dev        # http://localhost:3000
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README (Japanese): [github.com/Takashi-Matsumura/jev-invoice-demo#readme](https://github.com/Takashi-Matsumura/jev-invoice-demo#readme)

## Limits and data handling

PDFs and page images stay on the machine, but the transcribed text is sent to TypeSafe. Japanese UI and README. Questions are written in English because Jev is documented as less accurate in Japanese.

## Review and maintenance

Reviewed **2026-12-02** (Europe/Sofia) at [commit 231db118af39](https://github.com/Takashi-Matsumura/jev-invoice-demo/tree/231db118af399135673d9f12b2226a8f28c11586). Inspected the README, LICENSE and `lib/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
