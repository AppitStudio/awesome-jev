# Storm Test

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local legal brief review app that uses Jev to find case facts a brief leaves out and to check replies to opposing arguments.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Sudarsh3301/storm-test) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/Sudarsh3301/storm-test](https://github.com/Sudarsh3301/storm-test) — source repository; run from source. |
| Pricing and access | Free to build from [source](https://github.com/Sudarsh3301/storm-test). The replay needs no key. Live use requires a TypeSafe key and Claude Code or another configured model, which may incur separate charges. Checked 2026-12-30. |
| Jev evidence | [jev_scan.py](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/jev_scan.py), [graph.py](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/graph.py) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [Sudarsh3301](https://github.com/Sudarsh3301). Independently curated. |
| Format | Web app (Python) |
| Platform and availability | Web browser, run locally from source; includes a replay using saved answers. Hackathon project. |
| Jev's role | Jev (jev-latest) compares passages of the case record with the brief, links gaps to weakened arguments and checks whether a reply gives a reason or conflicts with the record. |
| Requirements | Python 3.10+; for live use, a TypeSafe API key, Node.js for the Irys blackboard and Claude Code or a replacement model command. |
| License | [MIT](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/LICENSE) |

## When to use

- You want to find overlooked facts before finalizing a legal brief.
- You want an example combining document-wide Jev screening with verbatim quote checks.

## How it works

Jev scans every passage of the record against the brief. Attack agents read the highest-ranked passages and propose challenges, and code discards any quotation that does not appear in the source. Jev then connects each gap to arguments, and code computes argument strength. Uncertain results ask the user to read the passage.

## Get started

```sh
git clone https://github.com/Sudarsh3301/storm-test.git
cd storm-test
python -m http.server 8717 --directory web
```

Open `http://localhost:8717` and choose Watch the run or Try it yourself to use saved answers. For a live project, see the README commands for units.py, server.py and attack.py.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/README.md)
- Jev integration: [jev_scan.py](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/jev_scan.py)
- Jev integration: [graph.py](https://github.com/Sudarsh3301/storm-test/blob/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb/graph.py)

## Limits and data handling

The brief and record are sent to TypeSafe, and selected passages go to the configured larger model; the author warns against using it on confidential files without checking both providers' terms. Not legal advice, and a lawyer must verify results. The MIT license covers the code; included court filings are public records not covered by that license.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit a56ba6ca11f0](https://github.com/Sudarsh3301/storm-test/tree/a56ba6ca11f029816ef41a82fc7fb4e10dd37ddb). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
