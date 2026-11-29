# GhostMe by Brendan Boyle (Hacksgiving privacy agent that finds unwanted subscriptions and accounts and works on exiting them; Jev makes the calls)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Hacksgiving 2026 personal privacy agent on a Fly.io Sprite: it discovers unwanted subscriptions and forgotten accounts, researches how to leave each one, sends authorised opt-out or deletion requests over AgentMail and follows up, while protecting important mail and bringing consequential decisions to the owner. Jev handles mailbox triage, which links on a company's site matter and which deletion procedure the evidence supports, and how to read replies; code applies the authorisation rules.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/brendanboyle87/ghostme) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/brendanboyle87/ghostme#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build; runs on a Fly.io Sprite with TypeSafe and AgentMail connectors (your accounts). Checked 2026-11-29. |
| Jev evidence | [`src/classifier.js`](https://github.com/brendanboyle87/ghostme/blob/ee15b2a0d7065a8312ae6319d361236b203c30fd/src/classifier.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Brendan Boyle](https://github.com/brendanboyle87). Independently curated. |
| Format | Node.js web app |
| Platform and availability | Web dashboard on a Fly.io Sprite; AgentMail for email. |
| Jev's role | Jev makes the triage, research and reply-reading decisions; deterministic code authorises every action. |
| Requirements | Node.js; a Fly.io Sprite with TypeSafe and AgentMail connectors for live use. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- People who want help leaving mailing lists and accounts with approval before anything is sent.
- Mismatch: Gmail today; Gmail support is marked coming soon.

## How it works

`src/classifier.js` sends bounded evidence to the Sprites TypeSafe gateway (`/v1/systemone`, `jev-latest`) and validates the returned model and answers; the author reports 12 real Jev calls in the private Sprite. Integration evidence: [`src/classifier.js`](https://github.com/brendanboyle87/ghostme/blob/ee15b2a0d7065a8312ae6319d361236b203c30fd/src/classifier.js).

## Get started

Run the synthetic demo locally with npm.

```sh
git clone https://github.com/brendanboyle87/ghostme && cd ghostme
npm ci
npm start
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Status and evidence: [github.com/brendanboyle87/ghostme/blob/main/STATUS.md](https://github.com/brendanboyle87/ghostme/blob/main/STATUS.md)

## Limits and data handling

Mailbox signals and company pages are sent to TypeSafe in aggregated form. Demo data are synthetic. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-11-29** (Europe/Sofia) at [commit ee15b2a0d706](https://github.com/brendanboyle87/ghostme/tree/ee15b2a0d7065a8312ae6319d361236b203c30fd). Inspected the README and `src/classifier.js` at the pinned commit; no licence file present. Not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
