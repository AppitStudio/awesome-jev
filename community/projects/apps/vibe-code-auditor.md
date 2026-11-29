# Vibe-Code Auditor by royharden (security and quality score card for a deployed URL or public repo; Jev triages the findings)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Paste a deployed URL or public GitHub repo and get a security and quality score card. Deterministic auditors (secrets, headers, auth and Supabase RLS hints, accessibility, SEO, performance) produce findings with passive, read-only GET requests; Jev triages each by severity, exploitability and false-positive likelihood and picks which get an LLM-written fix; code scores and the result becomes a shareable report.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/vibe-code-auditor) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/vibe-code-auditor#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-triage/index.ts`](https://github.com/royharden/vibe-code-auditor/blob/ded7970b22425f310ab4fdb6f33c8aafbe69a278/supabase/functions/jev-triage/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Rules find issues, Jev triages them, code scores, the LLM writes fixes. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Builders of quick-shipped apps wanting a passive first audit.
- Mismatch: penetration testing; the scanner is read-only and passive by design.

## How it works

`supabase/functions/jev-triage/index.ts` sends each finding to the TypeSafe System One API (`jev-1.13.0`) with retries and a usage check. Integration evidence: [`supabase/functions/jev-triage/index.ts`](https://github.com/royharden/vibe-code-auditor/blob/ded7970b22425f310ab4fdb6f33c8aafbe69a278/supabase/functions/jev-triage/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/vibe-code-auditor && cd vibe-code-auditor
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- How it works: [github.com/royharden/vibe-code-auditor#how-it-works](https://github.com/royharden/vibe-code-auditor#how-it-works)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit ded7970b2242](https://github.com/royharden/vibe-code-auditor/tree/ded7970b22425f310ab4fdb6f33c8aafbe69a278). Inspected the README and `supabase/functions/jev-triage/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
