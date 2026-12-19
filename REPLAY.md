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

## Second replay: pre-registered rule

One repository can be a lucky pick. So before running the engine on anything new, the rule for choosing two more
repositories was written down and committed here, together with the repositories it chose. The run itself happens in a
later commit, and its numbers go below whatever they turn out to be, including if they look worse than vscode.

**Rule.** For each of two languages, TypeScript and Python, take public GitHub repositories in order of stars (most first,
`gh search repos --language=<lang> --sort=stars --archived=false`, forks are not returned) and pick the first one that meets
every condition:

1. Not `microsoft/vscode`, and not owned by the author of Ratchet.
2. An OSI approved license (GitHub license key in: MIT, Apache 2.0, BSD 2 or 3 clause, ISC, MPL 2.0, GPL 2 or 3, LGPL 2.1 or 3,
   AGPL 3, EPL 2, Unlicense, 0BSD, Zlib, BSL 1.0, EUPL 1.2, Artistic 2.0).
3. 50 to 500 contributors, as counted by the GitHub contributors API (`contributors?per_page=1&anon=false`, last page).
4. At least 200 pull requests merged in November 2026 (`is:pr is:merged merged:2026-11-01..2026-11-30`).
5. The replay can find its pull requests: at least 200 of the last 300 commits on the default branch before
   `2026-12-01T00:00:00Z` have a subject ending in `(#N)` or starting with `Merge pull request #N`.

**Range and engine.** The 200 most recent merged pull requests on the default branch before `2026-12-01T00:00:00Z`, read
exactly as in the first replay above: same replay script, same engine, same default rules, decision and
suppression checks off. If the run cannot find 200, that repository is reported as failed and the next one by stars is taken.

**Chosen** (by the selection script in the Ratchet app source, run 2026-12-19 02:56 UTC; every candidate looked at and why it was
skipped is in [`replay/calon.jsonl`](replay/calon.jsonl)):

| Language | Repository | Stars | Contributors (API) | Merged in Nov | Default branch at selection |
|---|---|---:|---:|---:|---|
| TypeScript | `morluto/rea` | 504,041 | 444 | 4,397 | `main` `c7b24b57` |
| Python | `huggingface/transformers` | 169,986 | 439 | 551 | `main` `71c2a8c1` |

Note on condition 3: the contributors API only links the first 500 author emails of a repository to GitHub users, so a
very large project can show fewer than 500. `huggingface/transformers` has far more people in its history than the 439
the API reports. The rule is applied as written; this is recorded here rather than changed after the fact.


### Second replay: result

Run on 2026-12-19 at 03:00 UTC on a build machine, one commit after the rule above (the rule was committed first in the
Ratchet app source, then the run, then this copy). Nothing was changed between the
two commits except adding the files below.

| Repository | Would fail | Could tighten | Pass | Median lines over (quartiles) |
|---|---:|---:|---:|---|
| `microsoft/vscode` (first replay) | 134 | 7 | 59 | 31.5 (7, 65) |
| `morluto/rea` | 96 | 6 | 98 | 20 (3, 43.5) |
| `huggingface/transformers` | 101 | 14 | 85 | 9 (3, 28.5) |

- **morluto/rea.** 92 of the 96 failures grow a file that was already over its limit; 4 push a file over for the first
  time. 35 were 10 lines over or less, 13 more than 100. Deciding files: 54 source (limit 800), 27 test (1,200), 15 docs
  (1,500). Largest tighten: 1,145 to 715 lines. 1,340 files measured, median 4 per pull request.
- **huggingface/transformers.** 99 of the 101 failures grow a file that was already over its limit; 2 are first time.
  53 were 10 lines over or less, 6 more than 100. Deciding files: 63 source, 38 test. Largest tighten: 1,815 to
  1,139 lines. 1,880 files measured, median 2 per pull request.
- Across the three repositories, about half or more of recent merged pull requests would fail on day one, and almost all
  of those failures are files that were already over the limit getting bigger. The new repositories fail less than
  vscode and by fewer lines, but neither is quiet: transformers has the most failures that are 10 lines over or less
  (53 of 101), which is the case a team would most likely want a decision record for.

Rows: [`morluto-rea.csv`](replay/morluto-rea.csv),
[`huggingface-transformers.csv`](replay/huggingface-transformers.csv) (same columns as the first replay).
Summary: [`ringkasan-second.json`](replay/ringkasan-second.json). Clone heads: `*.kepala.txt` in `replay/`.

### Second replay: limits

- Everything in the first replay's Limits applies: day-one baseline only, merged means accepted, squash subjects only.
- Two repositories chosen by stars are still not a random sample of codebases. Both are very active (`morluto/rea`
  merged 4,397 pull requests in November), so 200 pull requests cover under three days of `morluto/rea` (28 to 30 November) and
  about ten days of `transformers` (20 to 30 November).
- Condition 3 (contributors) did not filter much for large projects, for the API reason noted above.

## Where the failures come from

The `file` column of each replay CSV names the deciding file of a failing pull request (the file that went furthest over
its limit). Counting that column, with no new run and no network call, shows that the failures do not spread evenly over
a codebase. A small number of files that are already too big keep being touched.

| Repository | Failing pull requests | Distinct deciding files | Covered by the top 10 files | Files in more than one failure (pull requests) |
|---|---:|---:|---:|---|
| `microsoft/vscode` | 134 | 76 | 57 | 21 (79) |
| `morluto/rea` | 96 | 65 | 32 | 19 (50) |
| `huggingface/transformers` | 101 | 57 | 46 | 18 (62) |

Failing pull requests by kind of deciding file:

| Repository | Test | Docs | Source and config |
|---|---:|---:|---:|
| `microsoft/vscode` | 90 | 0 | 44 |
| `morluto/rea` | 27 | 15 | 54 |
| `huggingface/transformers` | 38 | 0 | 63 |

- **vscode.** The most frequent deciding file is a test file, `sessionsList.test.ts`, in 11 failing pull requests; two
  more test files follow with 10 each. All of the top five are test files.
- **morluto/rea.** The most frequent is a Markdown page, `docs/getting-started/installation.md`, in 6.
- **transformers.** The most frequent is `tests/test_modeling_common.py`, in 8, then a CI workflow file in 7.

For a team this means the first weeks of Ratchet are mostly about a short list of files. Splitting the ten most touched
files would have cleared between a third (rea) and nearly half (transformers) of the failures in these samples.

**Kind classifier** (chosen for this count, it mirrors the size classes in the default rules): a file is *test* when its
name contains `.test.` or `.spec.` or a directory on its path is `test`, `tests` or `__tests__`; *docs* when its extension
is `md`, `mdx`, `rst` or `adoc` and it is not a test; everything else is *source and config* (this includes CI workflow
YAML). Ties in the top 10 are broken by path, so the list is stable.

Counts: [`replay/punca.json`](replay/punca.json), made by a small standard library Python script in the app repository
from the three CSVs in `replay/`. Each count can be checked by hand from the `result` and `file` columns.
