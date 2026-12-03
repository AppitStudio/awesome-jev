# Herdr + Jev by itc-steve (Pi extension where Jev picks which local or hosted worker takes each delegated coding task)

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Experimental Pi coding-agent extension, a standalone fork of pi-herdr, that delegates coding tasks to local or hosted workers running in Herdr/Ovis terminal tabs. Jev reads a filtered description of each new job and picks a configured worker, while Herd queues jobs, reserves edit paths and collects reports. Private jobs are held to an explicit list of trusted workers, and the README is frank that redaction can miss secrets. Version 0.0.1 targets Wayland Linux and native Windows 11 and ships a 40-scenario offline routing evaluation.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/itc-steve/pi-herdr-jev) |
| Maintainer | [itc-steve](https://github.com/itc-steve). Independently curated. |
| Format | Pi extension (TypeScript, npm) |
| Requirements | Node.js 22.19+, Git and Pi 1.5.2+; Herdr with the Ovis plugin; TypeSafe access for `typesafe/jev-latest` in Pi's model registry; a local OpenAI-compatible model server and any cloud worker credentials. |
| License | [MIT](https://github.com/itc-steve/pi-herdr-jev/blob/1460a0b454416c6312780f968f9676511956b4db/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`src/herd/jev.ts`](https://github.com/itc-steve/pi-herdr-jev/blob/1460a0b454416c6312780f968f9676511956b4db/src/herd/jev.ts) at the pinned commit. |

## When to use

- Pi users who run a mix of local and hosted coding models and want each task routed to the right one automatically.
- Mismatch: confidential or regulated code; every new job's filtered text goes to hosted Jev, and redaction is not guaranteed.

## How it works

`src/herd/jev.ts` finds the `typesafe/jev-latest` classifier in Pi's model registry and asks it to pick a worker for each new job, validating confidence, probabilities and the worker allowlist and falling back to trusted workers when it can't rule out a need for private originals. Integration evidence: [`src/herd/jev.ts`](https://github.com/itc-steve/pi-herdr-jev/blob/1460a0b454416c6312780f968f9676511956b4db/src/herd/jev.ts).

## Get started

Install the dependencies and load the extension in Pi from an Ovis/Herdr terminal.

```sh
git clone https://github.com/itc-steve/pi-herdr-jev && cd pi-herdr-jev
npm ci --ignore-scripts
pi -e .
# configure herd.json and Pi's models.json as in the README
```

Live commands may contact TypeSafe (or the configured provider) and incur charges. These commands were not run on the review host.

## Examples and demos

- Privacy limits: [github.com/itc-steve/pi-herdr-jev#privacy-read-this-first](https://github.com/itc-steve/pi-herdr-jev#privacy-read-this-first)
- Redaction coverage: [github.com/itc-steve/pi-herdr-jev/blob/main/docs/redaction-coverage.md](https://github.com/itc-steve/pi-herdr-jev/blob/main/docs/redaction-coverage.md)

## Limits and data handling

Every new job, including private ones, sends filtered task text and some user context to hosted Jev. The default config allows a hosted fallback (DeepSeek Flash via OpenRouter) for private tasks when the local model is down; set `private.workers` to `["local"]` to prevent that. Experimental 0.0.1; the LICENSE names only the fork's author.

## Review and maintenance

Reviewed **2026-12-03** (Europe/Sofia) at [commit 1460a0b45441](https://github.com/itc-steve/pi-herdr-jev/tree/1460a0b454416c6312780f968f9676511956b4db). Inspected the README, LICENSE and `src/herd/jev.ts` at the pinned commit; nothing was installed or run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
