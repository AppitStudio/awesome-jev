# rjev

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

R client for TypeSafe Jev that sends state and typed choice, score and noul questions to the official System One endpoint and returns calibrated answers with probabilities and confidence.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/cedricbouffard/rjev) |
| Maintainer | [cedricbouffard](https://github.com/cedricbouffard). Independently curated. |
| Format | R package (MIT) |
| Requirements | R with httr and jsonlite, and a TypeSafe API key (`TYPESAFE_API_KEY` or `jev_set_key()`). |
| License | [MIT](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`R/jev.R`](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/R/jev.R) at the pinned commit. |

## When to use

- You work in R and want typed Jev decisions for routing, classification, scoring or guardrails.
- You want to mix several questions in one call that shares the state.

## How it works

`jev_decide()` posts state and questions built with `jev_choice()`, `jev_score()` and `jev_noul()` to `https://api.typesafe.ai/v1/systemone`, and returns a `jev_decision` list with the resolved model, answers and token usage. Temporary errors are retried, and a model version can be pinned. Integration evidence: [`R/jev.R`](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/R/jev.R).

## Get started

Install from a clone of the repository with R's package tools, for example:

```r
install.packages("path/to/rjev", repos = NULL, type = "source")
library(rjev)
jev_set_key("sk-...")  # or Sys.setenv(TYPESAFE_API_KEY = "sk-...")
```

Live calls send state and questions to TypeSafe and may incur charges. Not installed on the review host.

## Examples and demos

- Jev client: [github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/R/jev.R](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/R/jev.R)
- Vignette: [github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/vignettes/rjev.Rmd](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/vignettes/rjev.Rmd)
- Project README: [github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/README.md](https://github.com/cedricbouffard/rjev/blob/ba3c1230f330f3613cf12776c3fecba0a67b7a43/README.md)

## Limits and data handling

The LICENSE file contains only `YEAR` and `COPYRIGHT HOLDER` lines; MIT is declared in `DESCRIPTION`. Not on CRAN as far as the README shows. Unofficial client.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit ba3c1230f330](https://github.com/cedricbouffard/rjev/tree/ba3c1230f330f3613cf12776c3fecba0a67b7a43). Inspected the upstream README, `DESCRIPTION` (declares `MIT + file LICENSE`) and the `LICENSE` file (holds only the year and copyright holder), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
