# Peekray (free scam-link checker that asks Jev five questions about links no threat list knows)

[All projects](../README.md) · [Browser extensions](README.md#browser-extensions)

A free Chrome extension and website that check where a link really goes before you open it: Peekray unwraps short links and redirects, looks the destination up in OpenPhish, PhishTank and URLhaus, and for links no list knows asks Jev five questions in one call (phishing?, does the link text name a different place?, spammy?, overall Safe/Suspicious/Scam, would reading the page change the answer?). Its own rules sit on top and can only make the verdict more careful. Formerly LinkGuard.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://peekray.com) |
| Tags | `Closed source` · `Free` |
| Product homepage | [Peekray](https://peekray.com) |
| Pricing and access | Free Chrome extension ([Chrome Web Store](https://chromewebstore.google.com/detail/peekray/bmiolholodlhbdfecjihpkencpccknjp)) and free paste-a-link checker on [peekray.com](https://peekray.com); no account needed. Checked 2026-12-12. |
| Jev evidence | The vendor's [Jev page](https://peekray.com/jev) documents what Peekray sends to Jev (via TypeSafe AI's API), the five questions and how its rules use the answers; the creator [posted on X](https://x.com/jetwaniavinash/status/2131481281968193975) that Peekray is built on Jev. Closed source; the implementation was not inspected and TypeSafe traffic was not observed. |
| Disclosure | Closed source: the implementation could not be inspected; Jev use is documented on the vendor's own Jev page, not checked hands-on. Free extension and website; no relationship with the maintainer. AI-assisted catalog review; listing is not an endorsement. Discovered via X ([post](https://x.com/jetwaniavinash/status/2131481281968193975)). |
| Maintainer | Avinash Jetwani ([@jetwaniavinash](https://x.com/jetwaniavinash)). Independently curated. |
| Format | Chrome extension + hosted website |
| Platform and availability | Chrome extension; web checker at peekray.com (works on phones). |
| Jev's role | Judges links that none of the three public threat lists know: four scores and one choice, which Peekray's rules turn into Safe, Check first, Suspicious or Scam (vendor-documented). |
| Requirements | Chrome (extension) or any browser (website). No key or account. |
| License | Proprietary hosted service and extension; no public source. |

## When to use

- Checking a suspicious link from a text, email or DM without opening it, with an explanation of the verdict.
- Mismatch: replacing your browser's Safe Browsing or a managed security product; self-hosting.

## How it works

Per peekray.com/jev: Peekray sends Jev the final link, redirects, the link text and the first 120 characters of the page title (emails and long numbers removed) plus its own address checks, through TypeSafe AI's API; if Jev hasn't answered after 2.5 s it asks again, and after 9 s a rule-based check answers instead.

## Get started

Install the extension and rest the pointer on (or right-click) a link, or paste a link or a whole message on peekray.com.

## Examples and demos

- How Peekray uses Jev: [peekray.com/jev](https://peekray.com/jev)
- Privacy policy: [peekray.com/privacy](https://peekray.com/privacy)
- Creator's X post: [x.com/jetwaniavinash/status/2131481281968193975](https://x.com/jetwaniavinash/status/2131481281968193975)

## Limits and data handling

Closed source. Links you check (full address, link text, page title with emails and long numbers removed) go to Peekray's server and, for unknown links, to TypeSafe; see the privacy policy for retention. Jev can be wrong in both directions (the vendor says so); keep your browser's own protections on.

## Review and maintenance

Reviewed **2026-12-12** (Europe/Sofia). Closed source: the implementation could not be inspected. Read peekray.com, its Jev page (peekray.com/jev) and privacy policy; Jev use is vendor-documented, not observed. The extension was not installed and no link was checked on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
