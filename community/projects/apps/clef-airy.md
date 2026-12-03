# Clef Airy Decisions API Tester by ajdunn2 (Mac and Windows app for building and sending Jev, Ollama and Cloudflare decision requests)

[All projects](../README.md) · [Desktop apps](README.md#desktop-apps)

Desktop app for trying System One decision APIs without writing code: build a request from form fields or raw JSON, send it to TypeSafe Jev, a local Ollama decision model such as Clef, or Cloudflare Workers AI, and inspect the typed answers and probabilities. Saves calls and presets so you can rerun and compare them. Built with Laravel and NativePHP; signed installers for Apple Silicon, Intel Macs and Windows are on GitHub Releases (v1.2.1, 2026-12-03).

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ajdunn2/clef-airy) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Repository README](https://github.com/ajdunn2/clef-airy#readme) (source-built; no separate product site verified). |
| Pricing and access | Free MIT app and installers; BYOK provider costs. Checked 2026-12-03. |
| Jev evidence | [`app/Services/SystemOneClient.php`](https://github.com/ajdunn2/clef-airy/blob/3decf6a8b364c57335518ed6e236dfbe4edd0a7d/app/Services/SystemOneClient.php) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [ajdunn2](https://github.com/ajdunn2). Independently curated. |
| Format | Desktop app (Laravel + NativePHP/Electron) |
| Platform and availability | macOS (Apple Silicon and Intel) and Windows desktop installers. |
| Jev's role | One of the backends the app sends your test requests to; it shows Jev's answers, probabilities and confidence. |
| Requirements | macOS or Windows; a TypeSafe API key for Jev (or Ollama / Cloudflare credentials for the others). |
| License | [MIT](https://github.com/ajdunn2/clef-airy/blob/3decf6a8b364c57335518ed6e236dfbe4edd0a7d/LICENSE) |

## When to use

- Developers designing questions who want a Postman-style tool for decision APIs.
- Mismatch: production calls; it is a manual testing tool.

## How it works

`app/Services/SystemOneClient.php` posts your built payload to `https://api.typesafe.ai/v1/systemone` (or the selected backend) and lists models from `/v1/models`; `app/Http/Controllers/RunController.php` saves and replays runs. Integration evidence: [`app/Services/SystemOneClient.php`](https://github.com/ajdunn2/clef-airy/blob/3decf6a8b364c57335518ed6e236dfbe4edd0a7d/app/Services/SystemOneClient.php).

## Get started

Download the installer for your platform from GitHub Releases and add your API key in the app.

```sh
# macOS: download *-arm64.dmg or *-x64.dmg from https://github.com/ajdunn2/clef-airy/releases
# if Gatekeeper blocks it:
xattr -dr com.apple.quarantine '/Applications/Clef Airy Decisions API Tester.app'
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Releases: [github.com/ajdunn2/clef-airy/releases](https://github.com/ajdunn2/clef-airy/releases)

## Limits and data handling

Requests you build go to the provider you select, with the key you saved in the app. The README notes macOS may need the quarantine flag removed.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 3decf6a8b364](https://github.com/ajdunn2/clef-airy/tree/3decf6a8b364c57335518ed6e236dfbe4edd0a7d). Inspected the README, LICENSE and `app/Services/SystemOneClient.php` at the pinned commit and confirmed release v1.2.1 (2026-12-03) on GitHub; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
