# Jevvy by arjunatharvagupta-sys (plain-English yes/no, pick-one and how-much questions about any text, answered by Jev with a confidence)

[All projects](../README.md) · [Web apps](README.md#web-apps)

A friendly front end for Jev with no developer vocabulary on the page: paste an email, review or support ticket, ask a question in plain English and get a straight answer with a confidence number. It handles three kinds of question (yes/no, which of your options, and where something lands on a scale such as low to critical) and shows how every option scored, with specific messages for a wrong key, no credits, text too long or rate limits. One HTML page and a standard-library Python helper; nothing is stored.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/arjunatharvagupta-sys/jevvy) |
| Tags | `Source available` · `Free source build` · `BYOK` |
| Product homepage | [Repository README](https://github.com/arjunatharvagupta-sys/jevvy#readme) (source-built; no separate product site verified). |
| Pricing and access | Free source build (no licence file; the README calls it a personal project); BYOK TypeSafe costs. No hosted public instance found. Checked 2026-12-03. |
| Jev evidence | [`server.py`](https://github.com/arjunatharvagupta-sys/jevvy/blob/eca1f2767408e2a90e042679aa39f0e1ef505e52/server.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [arjunatharvagupta-sys](https://github.com/arjunatharvagupta-sys). Independently curated. |
| Format | Python standard-library server + single HTML page |
| Platform and availability | Local web app (Python helper on port 8710) or any small host you run; a static here.now variant is described. |
| Jev's role | Answers the user's yes/no, choice or scale question about the pasted text, with probabilities. |
| Requirements | Python 3; a TypeSafe API key. |
| License | No licence file on the reviewed commit. No open-source license is granted; do not treat as OSI open source. |

## When to use

- Non-developers who want to try Jev on their own text without writing JSON.
- Mismatch: batch or programmatic use; call the API or an SDK directly.

## How it works

`server.py` serves `index.html` and forwards each question to `https://api.typesafe.ai/v1/systemone` with your key, so the key never reaches the browser; the page turns your plain-English question into a `noul`, `choice` or `score` request and renders the answer back in words. Integration evidence: [`server.py`](https://github.com/arjunatharvagupta-sys/jevvy/blob/eca1f2767408e2a90e042679aa39f0e1ef505e52/server.py).

## Get started

Export your key and start the helper, then open the page.

```sh
git clone https://github.com/arjunatharvagupta-sys/jevvy && cd jevvy
export TYPESAFE_API_KEY=...
python3 server.py   # http://localhost:8710
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- README: [github.com/arjunatharvagupta-sys/jevvy#readme](https://github.com/arjunatharvagupta-sys/jevvy#readme)
- Sibling app Jevocado: [github.com/arjunatharvagupta-sys/jevocado](https://github.com/arjunatharvagupta-sys/jevocado)

## Limits and data handling

The text you paste and your question go to TypeSafe; the helper keeps no database or logs of your text. No licence file, so no reuse rights are granted.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit eca1f2767408](https://github.com/arjunatharvagupta-sys/jevvy/tree/eca1f2767408e2a90e042679aa39f0e1ef505e52). Inspected the README, licence status (no licence file) and `server.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
