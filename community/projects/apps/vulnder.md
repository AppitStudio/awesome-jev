# Vulnder by fullymiddleaged (CVE alerts for your stack ranked by real exploitation; Jev screens the input and judges how well matches fit)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A Cloudflare Worker and D1 app that takes a description of your stack, a lockfile, an SBOM or MCP config, or a scanner report (Nessus, Qualys, Tenable, Trivy, Grype) and ranks every matching CVE by evidence of exploitation (CISA KEV, EPSS, SSVC) rather than CVSS alone, explaining why. Jev screens free text before extraction (is it aimed at an AI rather than describing a stack, and what scale and hosting does it describe?) and, after matching, scores how well each close match suits the stack and which team owns each component; fixed logic acts on those answers and Jev never ranks CVEs or hides a match. Both steps fail open. Free to use at vulnder.com with no account, or self-host on your own Worker.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/fullymiddleaged/vulnder) |
| Tags | `Open source` · `Free` |
| Product homepage | [Product homepage](https://vulnder.com/) |
| Pricing and access | Free hosted site, no account needed. Self-hosting runs on Cloudflare's free plan; Jev calls are billed in your AI Gateway credits. Checked 2026-12-08. |
| Jev evidence | [`src/resolve/jev.ts`](https://github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/src/resolve/jev.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [fullymiddleaged](https://github.com/fullymiddleaged). Independently curated. |
| Format | Cloudflare Worker web app (TypeScript) |
| Platform and availability | Hosted web app (vulnder.com) or self-hosted Cloudflare Worker + D1 + Workers AI. |
| Jev's role | Screens the stack description for prompt injection, scale and hosting, and judges close-match fit and team ownership; ranking stays deterministic. |
| Requirements | A browser for vulnder.com; for self-hosting, a Cloudflare account with Workers, D1 and Workers AI (AI Gateway credits for Jev). |
| License | [Apache-2.0](https://github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/LICENSE) |

## When to use

- Small teams and admins who want CVE alerts for their own hardware and software, prioritised by real-world exploitation.
- Mismatch: a full vulnerability-management platform or scanner; it ranks known CVEs.

## How it works

`src/resolve/jev.ts` calls `ai.run('typesafe/jev', ...)` on the Workers AI binding with a timeout and retry cap, blocking input at an injection probability of 0.85 and asking up to 30 fit questions per call; outputs are schema-checked. Integration evidence: [`src/resolve/jev.ts`](https://github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/src/resolve/jev.ts).

## Get started

Use the hosted site, or deploy your own copy to Cloudflare.

```sh
# hosted: https://vulnder.com/
git clone https://github.com/fullymiddleaged/vulnder && cd vulnder
npm install
# see docs/SELF_HOSTING.md for bindings, secrets and seeding
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live site: [vulnder.com/](https://vulnder.com/)
- Self-hosting guide: [github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/docs/SELF_HOSTING.md](https://github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/docs/SELF_HOSTING.md)
- Engineering notes: [github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/docs/ENGINEERING.md](https://github.com/fullymiddleaged/vulnder/blob/530ff2d38e44989f33d81d57e20cff885c4754d6/docs/ENGINEERING.md)

## Limits and data handling

On vulnder.com, free text is sent to Workers AI (including Jev) to extract names; the README says Vulnder does not store what you enter and files are read in the browser. The licence covers the code, not the Vulnder name.

## Review and maintenance

Reviewed **2026-12-08** (Europe/Sofia) at [commit 530ff2d38e44](https://github.com/fullymiddleaged/vulnder/tree/530ff2d38e44989f33d81d57e20cff885c4754d6). Inspected the README, LICENSE and `src/resolve/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
