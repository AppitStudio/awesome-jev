# Spam Judge for SMF

[All projects](../README.md) · [SDKs and integrations](README.md#sdks-and-integrations)

Simple Machines Forum modification that classifies new registrations and first posts as spam or legitimate, with Jev as its default System One model.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dragomano/smf-spam-judge) |
| Maintainer | [dragomano](https://github.com/dragomano). Independently curated. |
| Format | Forum modification (PHP) |
| Requirements | Simple Machines Forum 2.1; PHP 8.2+ with cURL and mbstring; a TypeSafe or compatible API endpoint and key. |
| License | [BSD-3-Clause](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/Sources/SpamJudge/Strategy/SystemOneStrategy.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Strategy/SystemOneStrategy.php), [src/Sources/SpamJudge/Integration.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Integration.php) at the pinned commit. |

## When to use

- You administer a Simple Machines Forum and want to moderate new accounts and first posts.
- You want suspicious forum posts held for moderation instead of deleted.

## How it works

The modification sends registration details or a first post to the configured endpoint with a choice between ham, spam and review. Jev through the System One API is the default format, and OpenAI Decisions can be selected instead. Only a spam choice at or above the configured probability threshold restricts the account or unapproves the post. Decisions appear in an admin log. Integration evidence: [src/Sources/SpamJudge/Strategy/SystemOneStrategy.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Strategy/SystemOneStrategy.php), [src/Sources/SpamJudge/Integration.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Integration.php) at the pinned commit.

## Get started

Download the SMF package from the [project releases](https://github.com/dragomano/smf-spam-judge/releases) and add it to your SMF 2.1 forum. In the modification's settings, set the gateway URL to `https://api.typesafe.ai/v1/systemone`, choose TypeSafe System One, enter your API key and use jev-latest. Review the default threshold of 0.95 and choose a restricted member group.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/README.md)
- Jev integration: [src/Sources/SpamJudge/Strategy/SystemOneStrategy.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Strategy/SystemOneStrategy.php)
- Jev integration: [src/Sources/SpamJudge/Integration.php](https://github.com/dragomano/smf-spam-judge/blob/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d/src/Sources/SpamJudge/Integration.php)

## Limits and data handling

Sends usernames, email addresses and post content to the configured provider, and stores personal data including IP addresses in its local log; forum operators must check privacy obligations. Fails open when the provider is unavailable or returns an invalid response. Administrators and moderators are skipped.

## Review and maintenance

Reviewed **2026-12-30** (Europe/Sofia) at [commit 5dac13bab12c](https://github.com/dragomano/smf-spam-judge/tree/5dac13bab12cd5c93f0870bfa5b17a5c7fb7175d). Inspected the upstream README, LICENSE (BSD-3-Clause), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
