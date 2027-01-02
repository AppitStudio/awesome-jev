# linewhy

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Command-line tool that traces a code line through Git history past cosmetic edits, optionally asking Jev which commits changed its meaning.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/Sanket-Upreti/linewhy) |
| Maintainer | [Sanket-Upreti](https://github.com/Sanket-Upreti). Independently curated. |
| Format | Node.js CLI |
| Requirements | Node.js 22 or newer and Git 2.30 or newer; TYPESAFE_API_KEY when selecting Jev. |
| License | [MIT](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/jev.ts](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/src/jev.ts) at the pinned commit. |

## When to use

- You want to find the meaningful origin of a line changed later by formatting or renaming.
- You want an opt-in Jev classifier or second opinion for Git history analysis.

## How it works

For each commit affecting a line, linewhy sends the commit subject and diff details to Jev and asks what kind of change occurred. It passes over the commit only when cosmetic-change probabilities total at least 70%. The default mode uses local rules; other language models can also be selected or used as a second opinion. Integration evidence: [src/jev.ts](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/src/jev.ts) at the pinned commit.

## Get started

Install the released package and run it inside a Git repository:

```sh
npm install -g https://github.com/Sanket-Upreti/linewhy/releases/latest/download/linewhy.tgz
linewhy src/auth.ts:42
```

The default command runs locally. To use Jev, set TYPESAFE_API_KEY and explicitly select it. Live analysis sends commit messages and diffs to TypeSafe and may incur charges.

```sh
linewhy src/auth.ts:42 --provider jev
```

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/README.md)
- docs/reference.md: [docs/reference.md](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/docs/reference.md)
- test/providers.test.ts: [test/providers.test.ts](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/test/providers.test.ts)
- Jev integration: [src/jev.ts](https://github.com/Sanket-Upreti/linewhy/blob/df32b7c659e020a3d5028fef6eae6db72a71d80d/src/jev.ts)

## Limits and data handling

Line numbers refer to the last committed version. The threshold is a heuristic and the result is not proof of authorship or intent. Diffs are not scrubbed for secrets before being sent to an online provider. Jev cannot run the separate text-explanation command.

## Review and maintenance

Reviewed **2027-01-02** (Europe/Sofia) at [commit df32b7c659e0](https://github.com/Sanket-Upreti/linewhy/tree/df32b7c659e020a3d5028fef6eae6db72a71d80d). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm ci and npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
