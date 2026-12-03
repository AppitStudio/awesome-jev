# System One decision models (Jev): a technical survey by KeepWarm (Chinese-language selection guide with an English abstract)

[All projects](../README.md) · [Independent model research](README.md#independent-model-research)

Long-form technical survey, written in Chinese for engineering decisions rather than as a literature review: what Jev-style typed-decision models are, how they are trained and evaluated, where they pay off and where they break. Fourteen chapters and four appendices (about 270,000 characters, 52 figures, 115 references) classify 37 open-source implementations into five training postures and cover calibration, cascades, cost and latency, and security. Its headline view: Jev is a decision readout layer rather than a new model class, and adopting the paradigm and buying the product are separate decisions. Evidence checked up to 2026-10-26.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ZKeepCurious/jev-system-one-survey) |
| Maintainer | [KeepWarm (ZKeepCurious)](https://github.com/ZKeepCurious). Independently curated. |
| Format | Docs site (GitHub Pages) + Markdown source (CC-BY-4.0) |
| Requirements | A browser; the text is in Chinese, with an English abstract in the README. |
| License | [CC-BY-4.0](https://github.com/ZKeepCurious/jev-system-one-survey/blob/3bd79e0f6dab0dc858fdaa1ad96d5c7340b6f1c3/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`docs/jev-system-one-decisions-v1.0.md`](https://github.com/ZKeepCurious/jev-system-one-survey/blob/3bd79e0f6dab0dc858fdaa1ad96d5c7340b6f1c3/docs/jev-system-one-decisions-v1.0.md) at the pinned commit. |

## When to use

- Engineers choosing between hosted Jev, an open decision model or a plain LLM readout, who want one place that compares them.
- Mismatch: if you need a quick-start guide; this is a 14-chapter survey, in Chinese.

## How it works

The survey cites TypeSafe's docs, blog and model pages and the public Jev research report, and compares Jev with open reimplementations such as AnyJev, kev and laya; it makes no API calls. The full text is also published as a single Markdown file. Integration evidence: [`docs/jev-system-one-decisions-v1.0.md`](https://github.com/ZKeepCurious/jev-system-one-survey/blob/3bd79e0f6dab0dc858fdaa1ad96d5c7340b6f1c3/docs/jev-system-one-decisions-v1.0.md).

## Get started

Read it online, or clone the repo for the Markdown source.

```sh
# online: https://zkeepcurious.github.io/jev-system-one-survey/
git clone https://github.com/ZKeepCurious/jev-system-one-survey
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Online edition: [zkeepcurious.github.io/jev-system-one-survey/](https://zkeepcurious.github.io/jev-system-one-survey/)
- Implementation lineage (§6.2.2): [zkeepcurious.github.io/jev-system-one-survey/ch06.html](https://zkeepcurious.github.io/jev-system-one-survey/ch06.html)

## Limits and data handling

A secondary survey whose claims and benchmark numbers come from cited sources; the catalog has not verified them. Evidence was checked up to 2026-10-26, so later Jev releases are not covered.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 3bd79e0f6dab](https://github.com/ZKeepCurious/jev-system-one-survey/tree/3bd79e0f6dab0dc858fdaa1ad96d5c7340b6f1c3). Inspected the README, LICENSE (CC-BY-4.0), table of contents and the Markdown edition at the pinned commit; the online edition returned HTTP 200 on 2026-12-03. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
