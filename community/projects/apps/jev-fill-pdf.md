# jev-fill-pdf

[All projects](../README.md) · [Web apps](README.md#web-apps)

Browser tool for filling Japanese PDF forms, using Jev to match field labels to profile items while keeping the user's values in the browser.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/takumi-golf/jev-fill-pdf) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [ilove-ai.net/fill](https://ilove-ai.net/fill) — author's hosted page. |
| Pricing and access | Free to build from source; a self-hosted relay needs Vercel AI Gateway access and may incur inference and hosting charges. Checked 2027-01-01. |
| Jev evidence | [api/route.ts](https://github.com/takumi-golf/jev-fill-pdf/blob/6acb23ee016c10a774d461ed2edadb005944b0f1/api/route.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [takumi-golf](https://github.com/takumi-golf). Independently curated. |
| Format | Web app (JavaScript, TypeScript relay) |
| Platform and availability | Web browser; runs from source with a relay, and the author also offers a hosted page. |
| Jev's role | Jev chooses, for each PDF field, which profile item its nearby label refers to or answers none; the browser fills fields according to probability thresholds. |
| Requirements | Node.js and npm; for live mapping, Vercel with its OIDC token or an AI_GATEWAY_API_KEY. |
| License | [MIT](https://github.com/takumi-golf/jev-fill-pdf/blob/6acb23ee016c10a774d461ed2edadb005944b0f1/LICENSE) |

## When to use

- You need to fill Japanese government PDF forms whose fields have meaningless internal names.
- You want a form-mapping example that separates public labels from private values.

## How it works

The browser finds form fields and reads nearby text from the PDF or by OCR. After the user reviews and approves the outgoing data, a relay sends label fragments and profile item names to typesafe-ai/jev through Vercel AI Gateway. Code fills high-probability matches, marks uncertain ones for confirmation and leaves low-probability fields for manual selection.

## Get started

Clone and inspect the code and sample forms:

```sh
git clone https://github.com/takumi-golf/jev-fill-pdf.git
cd jev-fill-pdf
npm install
npm run inspect
```

The client is index.html. The relay handler api/route.ts is intended for a Next.js deployment and imports host-specific rate-limiting code, so integrating it requires providing that routing. The author's [hosted version](https://ilove-ai.net/fill) lets you drop in a form, run OCR if needed, approve the labels to send, review the filled fields and save.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/takumi-golf/jev-fill-pdf/blob/6acb23ee016c10a774d461ed2edadb005944b0f1/README.md)
- Jev integration: [api/route.ts](https://github.com/takumi-golf/jev-fill-pdf/blob/6acb23ee016c10a774d461ed2edadb005944b0f1/api/route.ts)

## Limits and data handling

Does not handle handwritten forms, XFA or skew correction. Review filled government forms before submitting. Label fragments and profile item names go to Vercel AI Gateway when mapping is requested; profile values remain in the browser. The hosted relay is rate-limited and falls back to manual selection when unavailable.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 6acb23ee016c](https://github.com/takumi-golf/jev-fill-pdf/tree/6acb23ee016c10a774d461ed2edadb005944b0f1). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
