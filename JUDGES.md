# Ratchet: testing guide for judges

Ratchet is a Bitbucket merge check: files that are already too big are frozen, and a frozen file may shrink but never grow.
This guide shows it on a synthetic demo repository. You need no account with us and no repository of your own.

## For judges: 3 minutes

You need a Bitbucket Cloud **team** workspace where you are an admin. Forge apps do not install on personal workspaces.

1. **Install Ratchet for Bitbucket** (about 30 s) with the installation link from the submission form.
2. **Try it on sample pull requests** (about 60 s; needs only Ratchet). Open any repository, then **Repository settings**,
   then **Ratchet**. The section **Try it on sample pull requests** shows three made-up pull requests, checked in your browser by
   the same engine as the merge check, with the default rules. Nothing is written to your repository. Pull request 1 fails
   because a frozen file grew from 1,432 to 1,498 lines, pull request 2 waits for a decision record, and pull request 3 passes
   and names the new, lower limit to commit.

**Optional: the live merge check.** Steps 3 to 6 add a second app, the demo helper, which creates a synthetic repository so you
can watch the real merge check run (about 3 minutes).

3. **Install the demo helper** "Ratchet demo" with its link from the testing instructions in the submission form, and create
   the demo repository (about 60 s).
   In Bitbucket open **Workspace settings**, then **Ratchet demo**, and press **Create demo repository**. Leave the Jira issue key
   empty. The helper creates a private repository `ratchet-demo` with synthetic code, a frozen baseline and three open pull
   requests. It does not touch any other repository, and it stops if a repository with that name already exists and was not
   created by it.
4. **Open the three pull requests** from the demo page and read the Ratchet panel on the Overview tab of each one (about 60 s):
   - "Add volume discounts to invoices" fails: a frozen file grew from 1,432 to 1,498 lines.
   - "DEMO-7 Index invoices by tax region" fails: it changes a database migration without a decision record.
   - "Move chart helpers out of the report builder" passes and suggests lowering the baseline from 2,210 to 1,980 lines.
5. **Turn on the merge check** (about 30 s). In **Workspace settings**, then **Custom merge checks**, press **Enable**. Then open
   `ratchet-demo`, **Repository settings**, then **Custom merge checks**, press **Add check**, choose Ratchet and the branch
   `main`, and save. Back on the demo page press **Run checks**: one small commit lands on each demo pull request and the merge
   check runs again on the new commit. The three results appear about 10 seconds after the click.
6. **Optional: watch a merge** (about 30 s). With the merge check from step 5 on, press **Try a merge** on the demo page. The
   helper opens a fourth pull request with one small passing change and merges it, so Ratchet checks it before the merge and
   again on merge. If Bitbucket refuses the first attempt because the check has not finished, the helper waits and tries again.
   The message names the merged pull request and links to it; that pull request shows "2 of 2 checks passed".
7. **Optional: connect Jira** (about 3 minutes; you need a Jira Cloud site where you are an admin). Install **Ratchet for
   Jira** with its link from the testing instructions in the submission form.
   In Bitbucket open `ratchet-demo`, **Repository settings**, then **Ratchet**, press **Show connection code** and copy it. In
   Jira open **Settings**, **Apps**, then **Ratchet connection**, paste the code, press **Connect**, then **Test connection**:
   it says "The connection works." Create an issue with the label `decision` and add its key to the description of
   "DEMO-7 Index invoices by tax region". Open the issue, then **View app actions** and **Ratchet**, and press **Run checks**
   on the demo page. About 10 seconds later that pull request passes with "Decision record:" and the issue key, and the
   Jira panel lists it as Passed.
7b. **Optional: let a frozen file grow** (about 2 minutes; needs step 7). Open the decision issue from step 7 and add one line
   to its description, in the format the Jira panel shows (it has a **Copy line** button):
   `Ratchet: allow src/billing/invoice-service.ts up to 1,520 lines`. Put the issue key in the description of
   pull request 1, "Add volume discounts to invoices", as well and press **Run checks** on the demo page. About 10 seconds later pull request 1 passes at
   1,498 lines and its panel reads "Allowed by" the issue key "up to 1,520 lines". Remove the line, press **Run checks** again,
   and it fails again. I measured this on the production apps on 19 December 2026.
8. **Optional: ask from an MCP client** (about 3 minutes; needs step 7 and an MCP client that supports OAuth, for example
   MCP Inspector). In admin.atlassian.com open your site, **Site settings**, **Connected apps**, then **Ratchet for Jira**, and
   under Tools press **Enable tools**. In the client add a streamable HTTP server at
   `https://mcp.atlassian.com/forge/b44d24cf-c7aa-4296-b83d-a2df5453a6c8`, connect, and accept the Atlassian consent screen for
   your site. The client lists five read-only tools: `issue-status`, `check-pull-request`, `explain-failure`,
   `room-to-grow` and `draft-decision-record`. Call `issue-status` with the
   issue key from step 7: it returns pull request 2 of `ratchet-demo` as passed, with the same message as the panel. Call
   `draft-decision-record` with a title, a background and a decision: it returns a Markdown decision record and the path to
   commit it at, and writes nothing. Each call took 2 to 4 seconds in my test.

Step 2 needs nothing but Ratchet. Step 4 shows the same three verdicts on real pull requests. Step 5 is the same verdict as a Bitbucket merge check. Step 6 is the only step that merges.
Step 7 shows the other way to record a decision: a Jira issue instead of a file in the repository. Step 7b is the one way a frozen file may grow: a decision record that names the file and a ceiling.
Step 8 asks the same questions from an agent, through Atlassian's MCP server.

## What to expect on each plan

On Bitbucket Free and Standard a failed custom merge check shows as a warning, and the merge is still allowed. Only Premium can
mark the check as Required, so that a failing pull request cannot be merged. Ratchet reports the same result on every plan.

## When you are done

Uninstall the demo helper if you installed it. It is the only part that can write to a repository. Ratchet itself only reads: its scopes are
`read:pullrequest:bitbucket`, `read:repository:bitbucket` and `storage:app`.

## If something looks wrong

- No Ratchet panel on a pull request: reload the page once after installing. The panel belongs to Ratchet for Bitbucket, not
  to the demo helper.
- **Create demo repository** stops with a message: a repository named `ratchet-demo` already exists in the workspace. Rename or
  delete it, or use another workspace.
- Pull request 2 still fails after you connect Jira in step 7: in Jira open **Settings**, **Apps**, then **Ratchet connection**
  and press **Test connection**. Then check that the issue carries the label `decision` and that its key is in the description
  of "DEMO-7 Index invoices by tax region".
- `issue-status` answers "Ratchet for Jira is not connected to Ratchet for Bitbucket yet.": finish the connection in step 7
  first.
- The merge check does not appear under **Add check**: **Custom merge checks** must be enabled for the workspace first (step 5).
