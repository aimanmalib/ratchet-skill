---
name: ratchet-mcp
description: Use the Ratchet MCP servers (Bitbucket and Jira) from an external agent such as Claude Code to check pull requests against a team's frozen code-size baseline, explain why a pull request fails the Ratchet check, and draft decision records.
---

# Ratchet over MCP (external agents)

Ratchet ships two Atlassian Forge apps, each exposing an MCP server through Atlassian's Forge MCP gateway once a site admin
has enabled MCP exposure for the app (Atlassian Administration → Connected apps):

| Server | Tools |
|---|---|
| **Ratchet** (Ratchet for Bitbucket) | `check-pull-request`, `explain-failure`, `read-baseline`, `draft-decision-record` |
| **Ratchet for Jira** | `issue-status`, `check-pull-request`, `explain-failure`, `room-to-grow`, `draft-decision-record` |

Connect with the app's MCP URL (`https://mcp.atlassian.com/forge/<appId>`), for example in Claude Code:
`claude mcp add --transport http ratchet <url>`. Sign in with your Atlassian account when prompted.

| App | App ID | MCP URL |
|---|---|---|
| Ratchet for Jira | `b44d24cf-c7aa-4296-b83d-a2df5453a6c8` | `https://mcp.atlassian.com/forge/b44d24cf-c7aa-4296-b83d-a2df5453a6c8` |
| Ratchet (Bitbucket) | `32f8163f-456d-4084-9d18-265943c4e60b` | `https://mcp.atlassian.com/forge/32f8163f-456d-4084-9d18-265943c4e60b` |

Tested from an outside client on the Jira server: `issue-status` and `draft-decision-record` (MCP Inspector, 14 December 2026),
`check-pull-request`, `explain-failure` and `room-to-grow` on pull request 1 of the demo (MCP Inspector, 18 December 2026). The
same day a coding agent with this skill called `explain-failure` and `room-to-grow` and proposed how to split the file. The Bitbucket consent screen offered no workspace
when I tried it, so its four tools have not been run from an outside client.

Access: on the Bitbucket server every tool checks your own access to the repository first, so a repository you cannot see is
refused. The Jira server checks your access to the issue only. Its `check-pull-request`, `explain-failure` and `room-to-grow` then read the
pull request that mentions that issue as the app, so anyone who can see the issue gets that pull request's file paths and line
counts, even without access to the repository.

## When to call which tool

- "Why does PR 12 in acme/billing fail Ratchet?" → `explain-failure` with `workspace`, `repository`, `pullRequest`.
  Explain each item in `sizes` (`grew` = grew past its frozen size, `new` = new file over the limit),
  loosened `baseline.changes`, `decisionRecord` when `satisfied` is false, and `suppressions.raised` (files whose
  lint or type suppression comments went up compared with the destination branch) when `suppressions.satisfied` is false.
- "Can this PR merge?" → `check-pull-request` (verdict `passed`, `fails-check` or `can-tighten`).
- "What is frozen on main?" → `read-baseline`.
- "Which PRs for DEMO-12 pass?" → `issue-status` on the Jira server.
- "How much can each file in this PR still grow?" → `room-to-grow` on the Jira server (`issueKey`, `pullRequest`): `room` is the
  lines left before the check fails, `overBy` the lines past that ceiling.
- On the Jira server, `check-pull-request`, `explain-failure` and `room-to-grow` take `issueKey` and `pullRequest` (the pull request must mention
  that issue), plus `repository` only when the tool asks for it. `nextSteps` is the smallest change that makes each item pass.
- A risky-path change needs a record → ask the author for title, background and decision, then `draft-decision-record`;
  return the Markdown and the `path` to commit it at, or name one of `jiraLabels` to add to the linked issue instead.
- A frozen file may grow only up to the ceiling a decision record names: the line `Ratchet: allow <path> up to <N> lines`
  in a linked Jira issue that keeps the `decision` label, or in a new `docs/decisions/<name>.md` in the pull request. Such a
  file comes back with `result` `allowed-by-decision` plus `decision.ceiling` and `decision.source`; take `<N>` from the
  author, never from the current size.

Rules: never invent a decision or a number; quote the tool's `message` for the verdict; pass `language: "ms"` for Malay.
If a tool returns `ok: false`, show its `error` in one sentence and suggest the next step.
