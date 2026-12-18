# Replay: 200 merged pull requests from microsoft/vscode

Ratchet's engine (the same code the merge check runs) was pointed at 200 pull requests that were already merged
into a large public repository. Nothing was tuned for the run: the repository, the range and the rules were fixed in
the replay script before any result was seen, and the numbers below are what came out.

## Result

| Verdict | Pull requests | Share |
|---|---:|---:|
| Would fail the check | 134 | 67% |
| Could tighten a limit | 7 | 3.5% |
| Pass | 59 | 29.5% |
| **Total** | **200** | |

- 131 of the 134 failures grow a file that was already over its limit before the pull request (frozen at that size).
  3 push a file over its limit for the first time.
- Among failing pull requests, the file that failed by the most went over the size allowed by a median of 31.5 lines
  (quartiles 7 and 65). 40 of them were 10 lines over or less; 21 were more than 100 over.
- 90 of the 134 deciding files are test files (limit 1,200 lines); 44 are source files (limit 800).
- 7 pull requests shrank a frozen file and would get a "tighten" suggestion; the largest drop was 2,728 to 2,347 lines.
- 1,985 files were measured in total, median 5 per pull request.

Per pull request rows: [`replay/replay.csv`](replay/replay.csv)
(columns `number, sha, result, file, before, after, limit, over, files_checked`; `file` is the deciding file).
Summary: [`ringkasan.json`](replay/ringkasan.json). Clone head: [`kepala.txt`](replay/kepala.txt).

## Method

- **Repository and range.** `microsoft/vscode`, branch `main`, first-parent history before `2026-12-01T00:00:00Z`.
  vscode squash-merges, so a merged pull request is a first-parent commit whose subject ends with `(#N)`; a commit whose
  subject starts with `Merge pull request #N` would also count. The 200 most recent such commits were taken, newest
  `153d1042` (#351340), oldest `d7885d3d` (27 Nov 2026).
- **What the check sees.** For each pull request the change is the merged commit against its first parent, which is the tip
  of `main` at merge time: the same comparison a Bitbucket merge check makes. Renames are followed (`git diff -M`).
  Line counts use the engine's own line counter; binary files (a NUL byte in the first 8,000 bytes) are not measured.
- **Day-one baseline.** vscode never ran Ratchet, so each pull request gets the baseline it would have on the day Ratchet
  is installed: every touched file that was over its limit on the parent is frozen at its parent size. A frozen file that
  grows fails; one that shrinks can tighten; a new file over its limit fails.
- **Rules.** The app's default rules, unchanged: 800 lines, 1,200 for test files
  (`**/*.{test,spec}.*`, `**/{test,tests,__tests__}/**`), 1,500 for docs. Generated, lock and vendored files are skipped
  by the default ignore list:
  `**/node_modules/**`, `**/vendor/**`, `**/{dist,build,out,coverage}/**`, `**/*.min.*`, `**/*.{lock,snap,map}`,
  `**/{package-lock,npm-shrinkwrap}.json`, `**/pnpm-lock.yaml`, and image, font and archive files.
- **Only the size ratchet.** vscode has no Jira decision records or `docs/decisions/` files, so the decision-record check
  and the suppression check were switched off for the replay . Turning them on would only add
  failures.

## Run it again

The replay script and its unit tests live in the Ratchet app source (`scripts/main-semula.sh`, `tests/main-semula.test.ts`).
It bundles the engine into one Node file, takes a shallow bare clone of vscode, and writes the files in `replay/`. The range
is pinned by date, so a rerun reads the same 200 commits.

## Limits

- **Day-one view only.** The baseline is rebuilt from each pull request's parent, so this measures what Ratchet would say
  to each pull request on its own. A team that had Ratchet for a month would have frozen numbers that only went down,
  and authors who see the check before they push would have split some files. The replay cannot show that change in
  behaviour.
- **One repository.** vscode has very large test files (the biggest deciding file is over 48,000 lines). A repository with
  smaller files would fail less often. The rate here is not a prediction for other codebases.
- **Merged means accepted.** All 200 were reviewed and accepted by vscode maintainers. A "would fail" verdict says the
  pull request grew a file past its limit, not that the change was wrong. A frozen number can only go down, so the way through
  is to split or trim the file in the same pull request.
- **Squash commits only.** Pull requests merged by other means (direct pushes, rebases without a `(#N)` subject) are not
  in the sample.
