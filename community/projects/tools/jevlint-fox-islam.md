# jevlint by Fox-Islam (linter that checks a Jev request for patterns the docs say the model handles badly)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A linter for the request you would send to Jev: a state plus its questions. Static rules (no key, no cost) flag documented weak spots such as overlapping choices or unclear instructions, and an optional probe asks Jev about each question. Ships as a PHP CLI with JavaScript and Python packages, plus worked examples and a per-check evidence page. Distinct from the listed JevLint and jev-lint, which lint code and text with Jev.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Fox-Islam/jevlint) |
| Maintainer | [Fox-Islam](https://github.com/Fox-Islam). Independently curated. |
| Format | CLI + library (PHP 8.3+, with npm and PyPI packages) |
| Requirements | PHP 8.3+ (or Node 20.19+ / Python 3.10+ for the ports). The static checks need no key; the probe needs `TYPESAFE_API_KEY`. |
| License | [MIT](https://github.com/Fox-Islam/jevlint/blob/e306e6842fc52d86b663e6fc3accb94ed0029972/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`php/src/Lint/ModelLinter.php`](https://github.com/Fox-Islam/jevlint/blob/e306e6842fc52d86b663e6fc3accb94ed0029972/php/src/Lint/ModelLinter.php) at the pinned commit. |

## When to use

- You write Jev requests by hand and want a check before shipping them, for example in CI.
- Mismatch: if you want to know whether answers are correct; the linter checks how a query is written, not its results.

## How it works

The static rules read the request JSON locally. With a key, `ModelLinter` sends probe questions to TypeSafe (two calls per question plus two for the query) and reports the findings with a severity and a probability, which the README explains are different things. Integration evidence: [`php/src/Lint/ModelLinter.php`](https://github.com/Fox-Islam/jevlint/blob/e306e6842fc52d86b663e6fc3accb94ed0029972/php/src/Lint/ModelLinter.php).

## Get started

Clone the repository and run the static checks on the bundled bad example, then on your own request body.

```sh
git clone https://github.com/Fox-Islam/jevlint
cd jevlint
composer install
./jevlint check examples/broken-triage.json --static-only
./jevlint check your-query.json        # also asks Jev; needs TYPESAFE_API_KEY
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Worked examples: [fox-islam.github.io/jevlint/examples.html](https://fox-islam.github.io/jevlint/examples.html)
- How good each check is: [github.com/Fox-Islam/jevlint/blob/e306e6842fc52d86b663e6fc3accb94ed0029972/docs/evidence.md](https://github.com/Fox-Islam/jevlint/blob/e306e6842fc52d86b663e6fc3accb94ed0029972/docs/evidence.md)

## Limits and data handling

The static checks run locally. The probe sends your state and questions to TypeSafe and is billed to your key. The rules target specific Jev builds, as the README notes; checks are the author's reading of TypeSafe's docs and were not re-verified here.

## Review and maintenance

Reviewed **2026-12-17** (Europe/Sofia) at [commit e306e6842fc5](https://github.com/Fox-Islam/jevlint/tree/e306e6842fc52d86b663e6fc3accb94ed0029972). Inspected the README, LICENSE, docs and `php/src/Lint/ModelLinter.php` at the pinned commit; npm shows `@phox-js/jevlint` 1.4.0 (MIT). The linter was not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
