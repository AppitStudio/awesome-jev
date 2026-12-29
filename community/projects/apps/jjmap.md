# jjmap

[All projects](../README.md) · [Web apps](README.md#web-apps)

Local web app, terminal UI and CLI that sorts a JMAP mailbox such as Fastmail into your categories with TypeSafe Jev and flags messages that need action.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/wyattjoh/jjmap) |
| Tags | `Open source` · `Free source build` · `BYOK` |
| Product homepage | [github.com/wyattjoh/jjmap](https://github.com/wyattjoh/jjmap) — source repository; run from source. |
| Pricing and access | [Free to run from source](https://github.com/wyattjoh/jjmap#requirements) (MIT). The synthetic demo needs no account. Live classification, including dry runs, is a paid TypeSafe call with your own key; a JMAP mailbox account is also required. Checked 2026-12-29. |
| Jev evidence | [src/classify.ts](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/src/classify.ts), [src/categories.ts](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/src/categories.ts) at the pinned commit. Source inspected; not run on the review host. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. |
| Maintainer | [wyattjoh](https://github.com/wyattjoh). Independently curated. |
| Format | Web app, terminal UI and CLI (TypeScript, Bun), MIT |
| Platform and availability | Local web app bound to 127.0.0.1, plus a terminal UI and CLI; run from source with Bun. |
| Jev's role | Core feature. One Jev request per email chooses a category and asks whether the message needs action and whether it is urgent. Synthetic demo mail does not use Jev. |
| Requirements | Bun 1.4.2 or newer; JMAP_BEARER_TOKEN with JMAP mail read/write access; TYPESAFE_API_KEY. |
| License | [MIT](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/LICENSE) |

## When to use

- You use Fastmail or another JMAP service and want automatic mailbox sorting.
- You want to preview classifications before applying changes to your mailbox.

## How it works

jjmap sends Jev the sender and recipient addresses, subject, timestamps, bulk-mail headers and up to 3,000 characters of the body. It decodes and checks the answer before planning changes, then moves the message, sets a color flag and marks it as triaged so later runs skip it.

## Get started

Offline demo with synthetic mail:

```sh
bun install
bun run web:demo
```

For a real mailbox, configure credentials and run bun link. Live dry run (paid, does not change mail):

```sh
bun run triage
```

Add --apply to move and flag messages.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/README.md)
- Jev integration: [src/classify.ts](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/src/classify.ts)
- Jev integration: [src/categories.ts](https://github.com/wyattjoh/jjmap/blob/f1fd07c44b50ad7ff627258a210bb688af6c297e/src/categories.ts)

## Limits and data handling

Applying changes writes to the mailbox as it goes, and stopping does not roll changes back. Email content used for classification goes to TypeSafe. It is built for Fastmail and uses Fastmail's color-flag scheme; the browser server can be exposed to other interfaces with --host.

## Review and maintenance

Reviewed **2026-12-29** (Europe/Sofia) at [commit f1fd07c44b50](https://github.com/wyattjoh/jjmap/tree/f1fd07c44b50ad7ff627258a210bb688af6c297e). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
