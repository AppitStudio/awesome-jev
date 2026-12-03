# Jev - A Decision Model by Tibor (explainer site that classifies a message as a boolean, a choice or a score, with the request in PHP or JavaScript)

[All projects](../README.md) · [Web apps](README.md#web-apps)

Explainer website for Jev that walks through its three question types on one message at a time, showing the question, the input and the request in PHP or JavaScript next to the answer and its probability. Run replays a recorded answer when no key is set and calls Jev through OpenRouter when one is. Built with Laravel and the Laravel AI SDK, with an `artisan jev:ask` yes/no command for the terminal.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/tibor-src/jev-site) |
| Tags | `Open source` · `Free` · `BYOK` |
| Product homepage | [Product homepage](https://jev.tibor.io) |
| Pricing and access | Free to read at jev.tibor.io; MIT source; live calls when self-hosted use your own OpenRouter key. Checked 2026-12-03. |
| Jev evidence | [`app/Jev/QuestionClassifier.php`](https://github.com/tibor-src/jev-site/blob/004e99e897a66bbc80960d127ab28e9795fc9538/app/Jev/QuestionClassifier.php) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Maintainer | [Tibor (Tee) (tibor-src)](https://github.com/tibor-src). Independently curated. |
| Format | Laravel (PHP 8.3) web app + Artisan command |
| Platform and availability | Public website (jev.tibor.io); self-hostable Laravel app. |
| Jev's role | Classifies the sample message for each section (boolean, choice or score) when a key is configured. |
| Requirements | To self-host: PHP 8.3+ with curl, mbstring, xml, zip and sqlite3; Composer 2; Node for assets; optionally an OpenRouter key for live calls. |
| License | [MIT](https://github.com/tibor-src/jev-site/blob/004e99e897a66bbc80960d127ab28e9795fc9538/LICENSE) |

## When to use

- Developers new to Jev who want to see each question type with copyable PHP or JavaScript requests.
- Mismatch: production use; it is a single-message explainer.

## How it works

`app/Jev/QuestionClassifier.php` calls the Laravel AI SDK's `classify('openrouter')` with `~typesafe/jev-latest` (configured in `config/ai.php`) and falls back to `RecordedAnswer` when `OPENROUTER_API_KEY` is empty. Integration evidence: [`app/Jev/QuestionClassifier.php`](https://github.com/tibor-src/jev-site/blob/004e99e897a66bbc80960d127ab28e9795fc9538/app/Jev/QuestionClassifier.php).

## Get started

Visit the live site, or run it locally.

```sh
git clone https://github.com/tibor-src/jev-site && cd jev-site
composer install && cp .env.example .env && php artisan key:generate
npm install && npm run build
php artisan jev:ask "Is the deploy finished?"   # needs OPENROUTER_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Live site: [jev.tibor.io](https://jev.tibor.io)
- What is Jev page: [jev.tibor.io/what-is-jev](https://jev.tibor.io/what-is-jev)

## Limits and data handling

With a key set, the sample messages you run go to OpenRouter and TypeSafe. Without a key the site replays recorded answers, so they are not live results.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 004e99e897a6](https://github.com/tibor-src/jev-site/tree/004e99e897a66bbc80960d127ab28e9795fc9538). Inspected the README, LICENSE and `app/Jev/QuestionClassifier.php` at the pinned commit; jev.tibor.io returned HTTP 200 on 2026-12-03. Nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
