# Marauders-map (pymarauder)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Python tool that takes a folder of books on one subject, uses TypeSafe Jev to find the ideas, judge which must be learned first and pick passages that explain each idea, and gives a reading path with book, section and page.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/sutanubhowmick/pymarauder) |
| Maintainer | [sutanubhowmick](https://github.com/sutanubhowmick). Independently curated. |
| Format | Python CLI/package (Apache-2.0) |
| Requirements | Python 3.11+, poppler, and a TypeSafe API key. |
| License | [Apache-2.0](https://github.com/sutanubhowmick/pymarauder/blob/de9986c8d178acb1921f47a8dca36f007037ee83/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/pymarauder/jev.py](https://github.com/sutanubhowmick/pymarauder/blob/de9986c8d178acb1921f47a8dca36f007037ee83/src/pymarauder/jev.py) at the pinned commit. |

## When to use

- You want a study path through several books on one subject, grounded in page references.
- You want an example of Jev making several typed judgments in a pipeline.

## How it works

Candidate ideas are extracted from the books; Jev decides which are ideas a student must learn, whether two are the same idea, which passages explain an idea, and how ideas connect, and the tool builds the prerequisite path from those answers. Integration evidence: [src/pymarauder/jev.py](https://github.com/sutanubhowmick/pymarauder/blob/de9986c8d178acb1921f47a8dca36f007037ee83/src/pymarauder/jev.py) at the pinned commit.

## Get started

```sh
pipx install pymarauder
```

See the README and documentation for the commands that build a path. Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/sutanubhowmick/pymarauder/blob/de9986c8d178acb1921f47a8dca36f007037ee83/README.md)
- Jev integration: [src/pymarauder/jev.py](https://github.com/sutanubhowmick/pymarauder/blob/de9986c8d178acb1921f47a8dca36f007037ee83/src/pymarauder/jev.py)

## Limits and data handling

Book passages are sent to TypeSafe for judgment, and calls may incur charges. It shows the books' own words rather than writing explanations.

## Review and maintenance

Reviewed **2026-12-27** (Europe/Sofia) at [commit de9986c8d178](https://github.com/sutanubhowmick/pymarauder/tree/de9986c8d178acb1921f47a8dca36f007037ee83). Inspected the upstream README, LICENSE (Apache-2.0), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
