# pe-activity-tagger by Ricky Kirkendall (tag private equity work activity to a deal, portfolio company, fund or firm ops: rules first, then Jev, then linked groups for review)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

A single-file, dependency-free Python example that attributes work events (documents, emails, meetings, calls) at a private equity firm. Rules settle the certain cases with no model call; Jev reads each title and answers bucket, sub-type, deal stage and whether the title describes the work, all in one call; the probabilities set a High, Medium or Low confidence and anything below High is flagged for a person. Events are then linked across people (same thread title) and across time (same person, same day) so one human answer settles a group. Ships with made-up sample events and offline tests.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/rkirkendall/pe-activity-tagger) |
| Maintainer | [Ricky Kirkendall](https://github.com/rkirkendall). Independently curated. |
| Format | Python script (stdlib only) |
| Requirements | Python 3.10+ and `TYPESAFE_API_KEY` (model `jev-latest`). `--dry-run` prints the Jev requests without calling the API. |
| License | [MIT](https://github.com/rkirkendall/pe-activity-tagger/blob/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`tagger.py`](https://github.com/rkirkendall/pe-activity-tagger/blob/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/tagger.py) at the pinned commit. |

## When to use

- A pattern for activity attribution or time tagging where only uncertain items should reach a human.
- Mismatch: a connected product; it reads a JSON file and has no calendar, email or CRM integration.

## How it works

`tagger.py` builds one request per event (`build_request`) and posts it to `https://api.typesafe.ai/v1/systemone` (`call_jev`); `tag_from_answers` maps the bucket probability to confidence (High at 85%+ with a descriptive title, Medium at 50%+). Known deal codenames take their stage from the firm's deal list, not the model. Integration evidence: [`tagger.py`](https://github.com/rkirkendall/pe-activity-tagger/blob/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/tagger.py).

## Get started

Run it on the bundled sample events, or print the requests first with `--dry-run`.

```sh
git clone https://github.com/rkirkendall/pe-activity-tagger && cd pe-activity-tagger
python3 tagger.py sample_events.json --dry-run
export TYPESAFE_API_KEY=...
python3 tagger.py sample_events.json
python3 -m unittest discover -s tests
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Sample events: [github.com/rkirkendall/pe-activity-tagger/blob/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/sample_events.json](https://github.com/rkirkendall/pe-activity-tagger/blob/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/sample_events.json)
- Tests: [github.com/rkirkendall/pe-activity-tagger/tree/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/tests](https://github.com/rkirkendall/pe-activity-tagger/tree/c301b7b4cc97b4f0a6127aaf0d33807863891a7a/tests)

## Limits and data handling

Event titles are sent to TypeSafe. Sample events are made up; no accuracy figures are reported. First public commit 2026-12-10.

## Review and maintenance

Reviewed **2026-12-11** (Europe/Sofia) at [commit c301b7b4cc97](https://github.com/rkirkendall/pe-activity-tagger/tree/c301b7b4cc97b4f0a6127aaf0d33807863891a7a). Inspected the README, LICENSE and `tagger.py` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
