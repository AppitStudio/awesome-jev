# ci-kit

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Go executable that reviews pull requests, checks repository rules, compares screenshots, prepares release notes and diagnoses failed GitHub Actions runs; its lint, PR brief and CI diagnosis can use TypeSafe Jev as a decision provider.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/liorheber/ci-kit) |
| Maintainer | [liorheber](https://github.com/liorheber). Independently curated. |
| Format | Go CLI and GitHub Actions (MIT) |
| Requirements | The ci-kit binary; all five tools work without a model key. Jev decisions need TYPESAFE_API_KEY or JEV_API_KEY, or a Vercel AI Gateway key. |
| License | [MIT](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [internal/jevlint/provider.go](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/internal/jevlint/provider.go) at the pinned commit. |

## When to use

- You want one CI tool for PR review, policy lint, screenshots, release notes and failed-run diagnosis.
- You want optional Jev decisions in CI without requiring a key for basic checks.

## How it works

Without keys, checks run locally. With decision rules and a key, lint sends changed lines and policy questions to a decision provider; automatic selection prefers Gateway, then TypeSafe. Release-note and diagnosis flows can use Jev to assess impact or check text against evidence. Integration evidence: [internal/jevlint/provider.go](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/internal/jevlint/provider.go) at the pinned commit.

## Get started

```sh
ci-kit lint --offline --explain
```

See the README for downloads (v0.4.0 at review) and workflow setup. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/README.md)
- docs/lint.md: [docs/lint.md](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/docs/lint.md)
- Jev integration: [internal/jevlint/provider.go](https://github.com/liorheber/ci-kit/blob/3db59d8584fbe4e8855afd922d694f1ee18601f9/internal/jevlint/provider.go)

## Limits and data handling

Model-assisted features are optional. Changed lines, policy text or CI context can be sent to the chosen provider, and calls may incur charges. Existing jev-lint workflows and policies remain supported.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit 3db59d8584fb](https://github.com/liorheber/ci-kit/tree/3db59d8584fbe4e8855afd922d694f1ee18601f9). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
