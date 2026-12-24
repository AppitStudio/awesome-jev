# resume by ZephyrDeng (find past coding-agent sessions, with optional Jev reranking)

[All projects](../README.md) · [Search and retrieval](README.md#search-and-retrieval)

Go CLI that finds past Claude Code, Codex, pi or Antigravity sessions on your machine by keyword and resumes them in their original git worktree, with optional TypeSafe Jev reranking of the top local matches.

| At a glance | Details |
| --- | --- |
| Source | [Source](https://github.com/ZephyrDeng/resume) |
| Maintainer | [ZephyrDeng](https://github.com/ZephyrDeng). Independently curated. |
| Format | Go CLI with built-in SQLite and fzf (MIT) |
| Requirements | macOS or Linux; optional TypeSafe API key and `RESUME_JEV_URL` for Jev reranking. |
| License | [MIT](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/LICENSE). External project keeps its own license. |
| Disclosure | AI-assisted catalog review; no affiliation with the maintainer. Listing is not an endorsement. Install and live calls not run on the review host. |
| Jev evidence | [`jev.go`](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/jev.go) at the pinned commit. |

## When to use

- You want to find and continue an old coding-agent session by keyword.
- You want an optional Jev pass that reorders local matches by relevance to your query.

## How it works

resume indexes local session titles, paths, branches and conversation text in SQLite and shows matches in a picker. With Jev reranking enabled, after you stop typing it sends the query and summaries of up to 40 local matches to the configured Jev endpoint and reorders them; on failure or timeout it keeps the local order. Integration evidence: [`jev.go`](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/jev.go).

## Get started

Install with the upstream instructions (release binary), then:

```bash
resume                      # recent sessions
resume checkout flaky test  # matches titles, paths, branches and the conversation itself
```

Jev reranking is optional and off by default; enabling it sends conversation excerpts to TypeSafe (or a compatible gateway) and may incur charges. Not installed on the review host.

## Examples and demos

- Jev reranking client: [github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/jev.go](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/jev.go)
- Chinese README: [github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/README.zh-CN.md](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/README.zh-CN.md)
- Project README: [github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/README.md](https://github.com/ZephyrDeng/resume/blob/6fe2f7520afef1be58dbd8707c766886cdb344f0/README.md)

## Limits and data handling

Everything is local unless Jev reranking is on. The README notes that reranking sends titles, project folders, dates and passages from up to 40 sessions, about 9,000 tokens per run. CLI messages are currently in Chinese.

## Review and maintenance

Reviewed **2026-12-24** (Europe/Sofia) at [commit 6fe2f7520afe](https://github.com/ZephyrDeng/resume/tree/6fe2f7520afef1be58dbd8707c766886cdb344f0). Inspected the upstream README, license file (`MIT`), and the Jev integration file linked above; install and live inference were not run on the review host. Catalog checks (`npm run check`) ran locally; they verify navigation, not project claims. AI-assisted review.
