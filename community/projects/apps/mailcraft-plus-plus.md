# MailCraft++

[All projects](../README.md) · [Web apps](README.md#web-apps)

Self-hosted web mail client for one Gmail account that uses TypeSafe Jev to file messages into categories described in plain language.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/monstercameron/mailcraft-plus-plus) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/monstercameron/mailcraft-plus-plus](https://github.com/monstercameron/mailcraft-plus-plus) — source repository; run from source. |
| Pricing and access | Free to self-host (MIT; upstream code is dual-licensed MIT or Apache-2.0). Needs a Gmail account for real mail. AI features are optional and use your own provider keys, which may incur charges; hosting is separate. Checked 2026-12-29. |
| Jev evidence | [relay/main.go](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/relay/main.go), [relay/sealed.go](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/relay/sealed.go) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [monstercameron](https://github.com/monstercameron). Independently curated. |
| Format | Web app (Rust, Go relay), MIT |
| Platform and availability | Web browser on a Linux host running Docker; optional separately built Android companion. Early-stage, based on a fork of MailCraft. |
| Jev's role | Optional. With TYPESAFE_API_KEY set, Jev scores each message against every user-defined category and can assign a junk score; GPT-6 Luna separately handles summaries, writing help and an optional second look at borderline junk. |
| Requirements | Linux with rootful Docker Engine, Docker Compose, OpenSSL and sudo for the documented local setup; TYPESAFE_API_KEY for Jev and OPENAI_API_KEY for Luna features. |
| License | [MIT](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/LICENSE-MIT) |

## When to use

- You want to sort Gmail into overlapping categories that simple sender rules cannot express.
- You want a self-hosted inbox where AI features can be switched off completely.

## How it works

You describe what belongs in a category, with examples of what to include and exclude. Jev scores categories independently, every category at 75% or above applies, and the first matching rule picks the folder. Filing only changes the view inside MailCraft++; it does not move the original mail in Gmail. An optional junk filter leaves uncertain messages in the Inbox when a second-opinion answer is invalid or times out.

## Get started

From the repository root, follow the one-time setup in Try it locally, which creates an encryption key and starts the containers with docker compose up --build -d. Open <http://127.0.0.1:8772/?sample> to explore invented messages without an account or provider key. Add TYPESAFE_API_KEY to the private .env file and recreate the container to enable paid Jev classification.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/README.md)
- Jev integration: [relay/main.go](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/relay/main.go)
- Jev integration: [relay/sealed.go](https://github.com/monstercameron/mailcraft-plus-plus/blob/1e7206ede93e057f9f50a2f81749d5a3852ff379/relay/sealed.go)

## Limits and data handling

One owner and one editing tab at a time. Jev receives category guidance, sender domain and role, subject and up to 2,400 characters of message text; masking is best effort. Cached mail is encrypted on disk. The default local port has no password, so use it only on a trusted machine and set up authentication before exposing the service.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit 1e7206ede93e](https://github.com/monstercameron/mailcraft-plus-plus/tree/1e7206ede93e057f9f50a2f81749d5a3852ff379). Inspected the upstream README, LICENSE-MIT (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
