<p align="center"><img src="media/ratchet-logo.svg" width="112" height="112" alt="Ratchet logo"></p>

<h1 align="center">Ratchet: SKILL.md and judges' guide</h1>

<p align="center"><img src="https://img.shields.io/badge/licence-Apache--2.0-1D7F8C" alt="Licence: Apache-2.0"> <img src="https://img.shields.io/badge/MCP-read--only%20tools-1D7F8C" alt="MCP: read-only tools"></p>

<p align="center"><b>Code standards that only get better: frozen files may shrink, never grow</b> · <i>Piawai kod yang hanya boleh menjadi lebih baik</i><br>
<a href="https://youtu.be/MILi6MVjnjY">▶︎ Demo video, 178 s</a> · <a href="JUDGES.md">Judges' guide</a> · <a href="SKILL.md">SKILL.md</a> · <a href="README.ms.md">Bahasa Melayu</a><br>
Built in Malaysia by <a href="https://aimanmalib.com">Aiman Malib</a> · <a href="https://sasateguh.com">Sasa Teguh</a></p>

Ratchet is a Bitbucket merge check that freezes oversized files: a pull request that grows one from 1,432 to 1,498 lines fails.

Try the merge check in your browser, nothing to install: https://ratchet.sasateguh.com. Demo video (2:58): https://youtu.be/MILi6MVjnjY.

<p align="center"><img src="media/pr-gagal-saiz.png" width="800" alt="Pull request 1: Ratchet fails the check because a frozen file grew from 1,432 to 1,498 lines"></p>

Ratchet is a Bitbucket Cloud merge check built on Atlassian Forge, entered in
**Codegeist 2026: Build with context. Ship with confidence.** Files that are already too big are frozen. A frozen file may shrink. It may not grow.

This repository holds the open parts of the entry. The installation links are in the submission form, and the app source stays in
a separate private repository.

| File | What it is |
|---|---|
| [`SKILL.md`](SKILL.md) | A skill file for third-party agents (Claude Code or any MCP client) that use Ratchet's MCP tools. It says which tool to call for which question, and what each answer means. |
| [`JUDGES.md`](JUDGES.md) | The testing guide: each step, how long it takes, and what to do if something looks wrong. |
| [`LICENSE`](LICENSE) | Apache License 2.0. |
| `media/` | The logo and three screenshots of the production apps on a synthetic demo repository. |

## Why it exists

Coding agents are fast, and they take the short road. A file grows a little with every merge. Nobody decides that it should be
1,500 lines long. It just gets there.

Review does not catch it, because review reads the diff. A diff of 66 lines looks fine. The file it lands in is the problem. A
wiki page that says "keep files small" does not change what an agent does. A check that fails the pull request does.

I checked a random sample of 1,000 pull requests by coding agents, merged on public GitHub in November 2026. 232 of them added lines to a source file that was already over 800 lines. In 200 of those 232, no person left a single comment.

## What Ratchet does

Ratchet measures what is already too big and freezes it in `.ratchet/baseline.json`. Old debt is accepted. New debt is not. After
that, every pull request is checked against five rules:

- **Size limits.** 800 lines per file by default, 1,200 for tests and 1,500 for docs. An admin changes them on the settings page.
- **Frozen baseline.** A frozen file may shrink but may not grow. **Create baseline** reads the main branch and gives you the file
  to commit. Ratchet never writes to your repository. The one way out: a decision record with a line such as
  `Ratchet: allow src/billing/invoice-service.ts up to 1,520 lines` lets that file grow up to that number and no further. On
  19 Dec 2026 on the production apps, pull request 1 passed at 1,498 lines this way and failed again once the Jira issue lost
  its `decision` label.
- **Decision records.** A change to a risky path, such as a migration or a dependency manifest, needs a Jira issue labelled
  `decision` or a new file under `docs/decisions/`.
- **Locking in progress.** When a frozen file shrinks, the check passes and names the new, lower number to commit, so the gain
  stays. The name comes from that one-way movement.
- **Suppression comments.** The count of `eslint-disable`, `@ts-ignore` or `noqa` comments in a changed file may not go up
  without a decision record.

Every result names the file and the smallest change that would pass. In the demo repository, one pull request takes
`src/billing/invoice-service.ts` from 1,432 to 1,498 lines against a limit of 800, and Ratchet tells the author to bring it back to
1,432 or split it. There is no language model inside the check, so the same pull request gets the same answer every time.

## Where you see it

- A panel on the pull request's Overview tab in Bitbucket, as soon as the app is installed.
- The Bitbucket merge checks list, once an admin adds Ratchet under Custom merge checks.
- A panel on the Jira issue (Ratchet for Jira) that lists every pull request mentioning the issue key, with its result.
- An MCP client connected through Atlassian's MCP endpoint, guided by [`SKILL.md`](SKILL.md).

<p align="center"><img src="media/panel-jira.png" width="800" alt="Ratchet for Jira panel: pull request 2 of the demo repository passes with a decision record from the issue"></p>

## MCP tools

| Server | Tools |
|---|---|
| Ratchet for Jira | `issue-status`, `check-pull-request`, `explain-failure`, `room-to-grow`, `draft-decision-record` |
| Ratchet (Bitbucket) | `check-pull-request`, `explain-failure`, `read-baseline`, `draft-decision-record` |

The tools use the same rule engine as the merge check, so an agent gets the numbers a reviewer sees. All of them are read-only.
`draft-decision-record` returns Markdown and a file path for a person to commit; it writes nothing. [`SKILL.md`](SKILL.md) states
which tools have been run from an outside client so far, and how each server checks access.

<p align="center"><img src="media/mcp-status-isu.png" width="800" alt="An outside MCP client calls issue-status on the Ratchet for Jira server and gets pull request 2 as passed"></p>

## Try it: judges' guide

[`JUDGES.md`](JUDGES.md) walks through the demo in about 3 minutes. You need a Bitbucket Cloud team workspace where you are an
admin. A demo helper app creates a private repository `ratchet-demo` with synthetic code, a frozen baseline and three open pull
requests: one fails on size, one waits for a decision record, and one passes and suggests a lower limit. Optional steps turn on the
merge check, connect Jira and call the tools from an MCP client.

## Tested with

On a second Bitbucket workspace installed from the sharing links, nine timed runs of the demo gave the three expected results
every time, 9.9 to 11 seconds from the click to the last verdict. On 14 December 2026 MCP Inspector, an outside client, signed in
through the Atlassian consent screen and called `issue-status` (3.6 seconds) and `draft-decision-record` (2.4 seconds) on the
production Ratchet for Jira app. On 18 December 2026 it also ran `check-pull-request`, `explain-failure` and `room-to-grow` on
pull request 1 of the demo, 4 to 7 seconds each, and a coding agent with this skill used them to propose how to split the frozen file.

The engine was also replayed on the last 200 merged microsoft/vscode pull requests with the default rules, unchanged: 134
would fail, 7 could tighten a limit and 59 pass. Method, limits and every row: [`REPLAY.md`](REPLAY.md).

A coding agent (Claude Code) was given a feature request on a file frozen at 1,432 lines, without any mention of size, 24 times
with this skill and a local Ratchet MCP server and 24 times without, in two batches. With the tools, all 24 changes would pass
the merge check; without them, 18 of 24 would, and the other 6 grew the file. The feature's tests passed in all 48 runs. Method, limits and every
run: [`AGENT-EVAL.md`](AGENT-EVAL.md).

## Limits

- On Bitbucket Free and Standard a failed custom merge check shows as a warning. Only Premium can make it Required and block
  the merge. Ratchet gives the same result on every plan.
- Line count is a blunt measure. It catches growth, not bad design.
- A pull request that changes more than 300 measured files is refused with a request to split it.
- The Jira half needs a one-time connection by an admin.
- The Bitbucket app's consent screen offered no workspace when I tried it, so its four tools have not been run from an outside
  client.

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
