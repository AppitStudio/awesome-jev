# Trace Forensics by royharden (upload an AI-agent run trace; Jev screens every step for risk, code builds the incident timeline)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Forensic timeline for AI-agent run traces (native JSON, OpenAI chat messages or generic JSONL). Jev screens every tool call and agent message in batches of eight for risky, out-of-scope, destructive, track-covering, self-modifying or injected-instruction behaviour; code turns the answers into severity levels, incidents and a run risk score with Paranoid/Balanced/Relaxed presets; an LLM writes the incident report only on demand.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/royharden/trace-forensics) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/royharden/trace-forensics#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build on Supabase; you supply TypeSafe and LLM keys and a Supabase project. Checked 2026-11-29. |
| Jev evidence | [`supabase/functions/jev-scan/index.ts`](https://github.com/royharden/trace-forensics/blob/549888afcb847e78404f0c656dcb0528d03f7117/supabase/functions/jev-scan/index.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [royharden](https://github.com/royharden). Independently curated. |
| Format | TypeScript web app + Supabase edge functions |
| Platform and availability | Web app on Supabase (edge functions + Postgres). |
| Jev's role | Jev screens each trace step; code assigns severity; the LLM writes the report on request. |
| Requirements | A Supabase project, a TypeSafe API key and (for the writing step) an LLM key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Teams reviewing what their agents actually did after a run.
- Mismatch: live blocking; it audits recorded traces.

## How it works

`supabase/functions/jev-scan/index.ts` posts batched trace steps to the TypeSafe System One API (`jev-1.13.0`). Integration evidence: [`supabase/functions/jev-scan/index.ts`](https://github.com/royharden/trace-forensics/blob/549888afcb847e78404f0c656dcb0528d03f7117/supabase/functions/jev-scan/index.ts).

## Get started

Deploy the Supabase functions with your keys and run the web app (see the README).

```sh
git clone https://github.com/royharden/trace-forensics && cd trace-forensics
# set TypeSafe/LLM keys as Supabase secrets, deploy functions: see README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Overview: [github.com/royharden/trace-forensics#overview](https://github.com/royharden/trace-forensics#overview)

## Limits and data handling

Inputs are sent to TypeSafe and the LLM provider. Trace contents go to TypeSafe. One of 15 Jev demos the author published together. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit 549888afcb84](https://github.com/royharden/trace-forensics/tree/549888afcb847e78404f0c656dcb0528d03f7117). Inspected the README and `supabase/functions/jev-scan/index.ts` at the pinned commit; no licence file present. Not run on the review host. Carried over from earlier runs. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
