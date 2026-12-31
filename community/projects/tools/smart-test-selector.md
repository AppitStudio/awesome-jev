# Smart Test Selector

[All projects](../README.md) · [Developer tools](README.md#developer-tools)

GitHub Action that asks Jev which tests a pull request may affect and passes a subset to the existing test runner, falling back to the full suite.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/dariuszparzygnat/smart-test-selector) |
| Maintainer | [dariuszparzygnat](https://github.com/dariuszparzygnat). Independently curated. |
| Format | GitHub Action (TypeScript) |
| Requirements | GitHub Actions; a TypeSafe API key for live scoring, stored as a repository secret. |
| License | [MIT](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/LICENSE) |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [src/providers/jev.ts](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/src/providers/jev.ts), [action.yml](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/action.yml) at the pinned commit. |

## When to use

- You want faster pull-request feedback from a large test suite.
- You want to compare proposed test subsets with full runs before relying on them.

## How it works

The default provider sends changed paths and test names to jev-1.16.0 and asks, for each test, whether the change could affect the behavior that test checks. Depending on configuration, opted-in code changes can also be shared. Code converts a validated subset into filters for runners including .NET, pytest, Go, Playwright, Jest and JUnit. The existing runner executes the tests. Integration evidence: [src/providers/jev.ts](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/src/providers/jev.ts), [action.yml](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/action.yml) at the pinned commit.

## Get started

Add the selector before your test step and pin it to a reviewed commit. Start in shadow mode:

```yaml
- name: Select tests
  id: selector
  if: github.event_name == 'pull_request'
  uses: dariuszparzygnat/smart-test-selector@e036b52192dee8bc7941602d3b89a5ffa83d6195
  with:
    api-key: <JEV_API_KEY>
    framework: pytest
    mode: shadow
```

Replace <JEV_API_KEY> with a reference to your Actions secret containing the TypeSafe key. Check out the repository with full history first, and follow the [runner examples](https://github.com/dariuszparzygnat/smart-test-selector/tree/e036b52192dee8bc7941602d3b89a5ffa83d6195/examples) to connect your test command. Live scoring calls TypeSafe and may incur charges.

Not run on the review host.

## Examples and demos

- Project README: [README.md](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/README.md)
- examples/pytest.yml: [examples/pytest.yml](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/examples/pytest.yml)
- examples/dotnet.yml: [examples/dotnet.yml](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/examples/dotnet.yml)
- Jev integration: [src/providers/jev.ts](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/src/providers/jev.ts)
- Jev integration: [action.yml](https://github.com/dariuszparzygnat/smart-test-selector/blob/e036b52192dee8bc7941602d3b89a5ffa83d6195/action.yml)

## Limits and data handling

The upstream project recommends running every test before merging. Push and merge-queue events always request all tests. Any output other than a validated subset should be treated as a request for the full suite. File paths, patches and test names may contain sensitive information.

## Review and maintenance

Reviewed **2026-12-31** (Europe/Sofia) at [commit e036b52192de](https://github.com/dariuszparzygnat/smart-test-selector/tree/e036b52192dee8bc7941602d3b89a5ffa83d6195). Inspected the upstream README, LICENSE (MIT), and the Jev integration files linked above; install and live inference were not run on the review host. Catalog checks (npm run check) ran locally; they verify navigation, not project claims. AI-assisted review.
