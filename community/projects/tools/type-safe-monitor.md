# TypeSafe Monitor

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

Command-line watcher that asks Jev through OpenRouter whether changes in a long-running job need attention, then returns JSON for the caller.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/finetuningsingh/type-safe-monitor) |
| Maintainer | [finetuningsingh](https://github.com/finetuningsingh). Independently curated. |
| Format | Python CLI (macOS, Linux) |
| Requirements | Python 3.11+ on macOS or Linux; an OpenRouter API key in OPENROUTER_API_KEY for live monitoring. |
| License | [MIT](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/type_safe_monitor_cli/cli.py](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/src/type_safe_monitor_cli/cli.py) at the pinned commit. |

## When to use

- You want an agent to pause while a background job runs and resume on meaningful changes.
- You need a shell-friendly watcher with distinct exit codes for decisions, errors and timeouts.

## How it works

The CLI watches files, standard input, a periodic probe command or a streaming command. It batches changes and asks Jev, by default typesafe/jev-1.13 through the OpenRouter Decisions API, whether the agent should resume. By default it wakes at a probability of 0.5 or higher; idle and maximum-wait timers can also return control. The caller decides what to do with the returned evidence. Integration evidence: [src/type_safe_monitor_cli/cli.py](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/src/type_safe_monitor_cli/cli.py) at the pinned commit.

## Get started

Try the offline synthetic demo from a checkout, then install:

```sh
git clone https://github.com/finetuningsingh/type-safe-monitor.git
cd type-safe-monitor
python3 examples/demo.py
python3 -m venv .venv
. .venv/bin/activate
python -m pip install .
```

With OPENROUTER_API_KEY set, watch a log:

```sh
type-safe-monitor wait --log progress.log \
  --task "Review the results when the export finishes or fails." \
  --idle-wake 120 --max-wait 1800
```

Live decisions may incur charges. The upstream demo uses scripted probabilities and needs no key.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/README.md)
- examples/demo.py: [examples/demo.py](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/examples/demo.py)
- Jev integration: [src/type_safe_monitor_cli/cli.py](https://github.com/finetuningsingh/type-safe-monitor/blob/6f6b2f9742c6cdcf4c431984035d113931c72db9/src/type_safe_monitor_cli/cli.py)

## Limits and data handling

Live mode sends the task, context and recent output to OpenRouter, with no general redaction of input text. Use a sanitized progress log. Command modes execute the supplied string in a shell with the user's permissions. The watcher can miss information outside retained text, so verify completion and failures independently.

## Review and maintenance

Reviewed **2027-01-01** (Europe/Sofia) at [commit 6f6b2f9742c6](https://github.com/finetuningsingh/type-safe-monitor/tree/6f6b2f9742c6cdcf4c431984035d113931c72db9). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
