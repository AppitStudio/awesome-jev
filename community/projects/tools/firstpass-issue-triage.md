# firstpass by prathameshfuke (a GitHub Action that does first-pass issue triage with Jev: type, severity, missing repro steps and possible duplicates)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A single Python script and workflow that runs when an issue is opened. Jev labels it bug, enhancement or question, gives bugs a low, medium or high severity label, asks for reproduction steps when a bug has none, and flags a possible duplicate among the 100 newest open issues and pull requests. When unsure it adds `needs-triage` instead. It never closes or edits issues, because issue text is untrusted.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/prathameshfuke/firstpass) |
| Maintainer | [prathameshfuke](https://github.com/prathameshfuke). Independently curated. |
| Format | Python script + GitHub Actions workflow |
| Requirements | A GitHub repository with Actions enabled and a `TYPESAFE_API_KEY` Actions secret. |
| License | [MIT](https://github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`firstpass.py`](https://github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/firstpass.py) at the pinned commit. |

## When to use

- Maintainers who want new issues labelled and nudged for repro steps without a full LLM bot.
- Mismatch: repositories that want issues closed or edited automatically.

## How it works

`firstpass.py` builds a `jev-latest` request with typed questions on type, severity, repro steps and duplicates, posts it to `https://api.typesafe.ai/v1/systemone`, and applies labels or a comment through the GitHub API above fixed thresholds. Integration evidence: [`firstpass.py`](https://github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/firstpass.py).

## Get started

Copy the script and workflow into your repository and add the secret; a dry run prints what it would do.

```sh
cp firstpass.py <your-repo>/ && mkdir -p <your-repo>/.github/workflows && cp .github/workflows/firstpass.yml <your-repo>/.github/workflows/
# add Actions secret TYPESAFE_API_KEY
GITHUB_REPOSITORY=owner/name GITHUB_TOKEN=... TYPESAFE_API_KEY=... python3 firstpass.py 42   # dry run
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Workflow: [github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/.github/workflows/firstpass.yml](https://github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/.github/workflows/firstpass.yml)
- Tests: [github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/test_firstpass.py](https://github.com/prathameshfuke/firstpass/blob/07883b690c282bb7e255ddeae791f8fd3b82c698/test_firstpass.py)

## Limits and data handling

Issue titles and bodies, plus the titles of recent issues and PRs, go to TypeSafe. The README says it was tested with made-up model answers only and its thresholds are untuned.

## Review and maintenance

Reviewed **2026-12-07** (Europe/Sofia) at [commit 07883b690c28](https://github.com/prathameshfuke/firstpass/tree/07883b690c282bb7e255ddeae791f8fd3b82c698). Inspected the README, LICENSE and `firstpass.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
