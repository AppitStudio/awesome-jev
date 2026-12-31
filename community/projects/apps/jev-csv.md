# Jev CSV

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local web app that asks Jev the same yes/no, category or scoring questions about every CSV row and writes resumable results to a new file.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Tanishqgoyal409/jev-csv) |
| Tags | `Source unverified` · `Free source build` · `BYOK` |
| Product homepage | [github.com/Tanishqgoyal409/jev-csv](https://github.com/Tanishqgoyal409/jev-csv) — source repository; run from source. |
| Pricing and access | No app purchase fee is documented; no license file, so reuse terms are unverified. The local app needs no project packages. Each live run, including the three-row test, sends requests to TypeSafe and may incur [charges](https://typesafe.ai/pricing). Checked 2026-12-31. |
| Jev evidence | [lib/jev.js](https://github.com/Tanishqgoyal409/jev-csv/blob/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b/lib/jev.js), [lib/job.js](https://github.com/Tanishqgoyal409/jev-csv/blob/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b/lib/job.js) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Tanishqgoyal409](https://github.com/Tanishqgoyal409). Independently curated. |
| Format | Local web app (Node.js) |
| Platform and availability | Local web browser; runs from source with Node.js 20 or later. |
| Jev's role | Jev answers the user's questions for each nonempty row using only the selected columns. |
| Requirements | Node.js 20 or later; TypeSafe API key. |
| License | No license file at the reviewed commit, so no open-source license is granted; reuse terms are unverified. |

## When to use

- You want to annotate a spreadsheet with custom questions without writing code.
- You need to pause and resume classification of a large CSV file.

## How it works

The user selects columns, writes questions and previews the prompt for the first row. The local server streams the CSV, sends selected fields to TypeSafe and saves progress about once a second. It slows down when rate-limited. Rows without answers get an explanation in a jev_error column and can be retried.

## Get started

```sh
git clone https://github.com/Tanishqgoyal409/jev-csv.git
cd jev-csv
node server.js
```

Open <http://localhost:4747>, load a CSV, choose columns and questions, and enter your TypeSafe API key. See SETUP.md for a first run with the sample file.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Tanishqgoyal409/jev-csv/blob/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b/README.md)
- Jev integration: [lib/jev.js](https://github.com/Tanishqgoyal409/jev-csv/blob/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b/lib/jev.js)
- Jev integration: [lib/job.js](https://github.com/Tanishqgoyal409/jev-csv/blob/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b/lib/job.js)

## Limits and data handling

The server accepts only local connections. Selected columns and questions are sent to TypeSafe. A category question always returns one of the offered categories, so add an other category if some rows may not fit. High concurrency increases the rate of billed requests.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit 1c4e9180b2cf](https://github.com/Tanishqgoyal409/jev-csv/tree/1c4e9180b2cf21d7d8ccfd2ca8fcd0dab8b8648b). Inspected the upstream README, repository file list (no LICENSE file), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
