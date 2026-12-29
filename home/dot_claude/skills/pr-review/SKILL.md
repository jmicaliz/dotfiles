---
description: Run the built-in code-review, then re-present its findings as F1, F2, ... each with an ELI5, how likely it is, and a PR comment to paste. Same arguments as /code-review.
disable-model-invocation: true
---

Never post to the PR. I rewrite the comments and post them myself.

Follow this workflow:

0. **Pick the target.**
   - No target, inside a `.claude/worktrees/pr-<n>` or `pr-<n>--*` worktree: the target is PR `<n>`.
   - No target anywhere else: run `git fetch origin`. If `git status --porcelain` is empty and `git rev-list --count HEAD --not origin/main origin/develop` (only the refs that exist) is 0, there is nothing to review: stop and ask for a PR number. Otherwise review the local changes and skip to step 3.
   - PR number: `gh pr view <n> --json headRefName,url,state`. If this repo has no such PR, try the other clones next to it with `gh pr view <n> -R <owner>/<repo>`, name the ones that have it, and stop. Do not switch repos.
   - Foundry PR URL: call `get_code_repository_pull_request` from the Foundry MCP server with the pull request RID in the URL, loading it with `ToolSearch` if needed. Its head branch is the target from here on, and its head commit must match the SHA in step 1. If the tool is unavailable, ask me for the branch.
   - Path: skip to step 3.
1. **Check out the target head.** Finish this before step 3, because the built-in reads surrounding files from the working tree.
   - Resolve the SHA in one Bash call so no other fetch can overwrite `FETCH_HEAD` in between. PR: `git fetch origin pull/<n>/head && git rev-parse FETCH_HEAD`. Branch: `git fetch origin <branch> && git rev-parse FETCH_HEAD`; if a local `<branch>` exists and `FETCH_HEAD` is an ancestor of it (`git merge-base --is-ancestor FETCH_HEAD <branch>`), use the local SHA instead so unpushed commits are reviewed. A branch with no remote copy uses its local SHA.
   - `<git-common-dir>` is `git rev-parse --path-format=absolute --git-common-dir` and `<main-root>` is its parent, even from inside another worktree.
   - `<slug>` is the head branch name with each run of characters outside `A-Za-z0-9._-` replaced by `-`.
   - Path: for a PR, the one entry in `git worktree list --porcelain` under `<main-root>/.claude/worktrees/` named `pr-<n>` or `pr-<n>--*`, skipping `prunable` entries; if several match, stop and list them. With no match, `pr-<n>--<slug>`. For a branch, the same lookup for `pr-<slug>-review`.
   - No worktree there: `git worktree add --detach <path> <sha>`. Never check out the branch by name and never create a branch. If `git worktree add` fails because the path exists, stop and report it.
   - Worktree there: if `git -C <path> status --porcelain` shows changes, stop and ask. Else save its HEAD as `<old-sha>`, then run `git -C <path> checkout --detach <sha>` if they differ.
   - If `git -C <main-root> check-ignore -q .claude/worktrees/` fails, append `.claude/worktrees/` to `<git-common-dir>/info/exclude`.
   - Move this session into it with the `EnterWorktree` tool, `path: <path>`, not `cd`, so the session is filed under the worktree and resumable from its window. Confirm with `pwd`. Run every later step, including "expand F2", from there.
   - Open it: `code -n <path>`. If `code` is not on `PATH`, skip this and say so.
   - Create or sync no `uv` env unless a test must run; then `uv sync` only the touched sub-project inside the worktree.
2. **React in Slack.** Only when the target is a PR number, or a branch where `gh pr view <branch> --json url` finds an open PR, and the Slack MCP tools are available. Add only the `eyes` reaction: never add any other emoji and never remove a reaction, including my own.
   - `<url>` is the PR URL without `https://`, `<n>` its number, and `<repo>` the repo name without the owner.
   - Search with `slack_search_public_and_private`, `include_bots: true`, keywords `"Review Required"` and `"<url>"`. Keep `[BOT]` results whose text starts with `[Review Required] <repo> (#<n>)`.
   - Confirm with `slack_read_thread`: the parent's sender must be `PR Ready for Review`.
   - `slack_add_reaction` with `eyes` on the newest one left. None left or a failed call: react to nothing and record why for the `Slack:` line. Never let this step stop the review.
3. **Run the review.** Invoke the `code-review` skill with `$ARGUMENTS`, changed in two ways: put the target from step 0 in place of a missing number or a Foundry URL, and add `--include-nits` if it is not there. It runs in the background; do nothing else until its findings arrive. If it fails or times out, say so and stop; do not review the diff yourself. If its instructions load into this turn instead, follow them, including the `ReportFindings` call, then continue here: I asked for the report in step 7, so print it even though the skill says not to print findings as text.
4. **Compare with last time.** Only for a PR. Read its `reviewThreads` with `gh api graphql` (`isResolved`, `isOutdated`, `path`, `line`, and each comment's author and body) and keep the threads I started (`gh api user -q .login`). If there are any, or `<old-sha>` differs from `<sha>`, this is a re-review: check each of my comments against the new code and mark it fixed, still open, or answered. Drop any finding I already commented on from the F list, since it is covered here.
5. **Check every finding yourself.** Read the cited lines, their callers, and their tests until you can fill in the layout from the code. Do not start subagents or another review. With `--fix`, check against the working tree after the built-in's edits. If a finding does not hold, leave it out of the F list and add a `Dropped on re-check:` line under the table with its location and the evidence that rules it out.
   - Before calling anything Important, find out whether it can happen here and whether it has, with one cheap check: a read-only query (always name the Databricks profile), a repro in a scratch directory, or git and PR history. Real but never seen and easy to undo is a Nit. If the check cannot run, say so under **How likely**.
   - Then read the diff once for its approach: names that no longer match what the code does, one dataset's rules in shared code, config or constants far from what they describe, something the repo already has, comments that are too long. Put at most three under **Worth asking**, as questions.
6. **Label and number.** `Important`: a bug a reviewer should block on. `Nit`: real but minor, including cleanups. `Pre-existing`: real, but the faulty lines predate the reviewed diff (check the diff or `git blame`), even when the diff touches the same function. Order Important, then Pre-existing, then Nit, keeping the built-in's order within each label, and number them F1, F2, ... in that order.
7. **Report** in the layout below. First relay any one-line notice the built-in opened with. With no findings, leave out the table and the F sections and keep the rest. After step 1, the SHA is the fetched head SHA, and with `--fix` say the edits are uncommitted in the worktree, not pushed.

**Follow-ups.** When I say:

- **"expand F2":** go deeper on that finding only: the full call path, the evidence, and a draft fix as a diff. If that changes the label, the ELI5, or the comment, say so first and print the new comment.
- **"clean up":** remove finished review worktrees, meaning those under `<main-root>/.claude/worktrees/` named `pr-<n>`, `pr-<n>--*`, or `pr-<n>-review` whose PR is `MERGED` or `CLOSED`. Skip the one this session is in, any where `git -C <path> status --porcelain` prints something, and any whose `git -C <path> reflog` shows a commit, cherry-pick, rebase, or merge made there. List what goes and what is skipped and why, then run `git worktree remove <path>` on each, never with `--force`. Otherwise never remove a worktree, and never call `ExitWorktree` with `remove`.

**Layout.** Link targets are absolute paths into the reviewed checkout (the worktree after step 1), since its VS Code window resolves relative links against a different root. Link text stays short.

`````markdown
**Approve.** Nothing blocking, 2 nits · `<branch>` at `<12-char SHA>`

**What this change does:** two or three plain sentences.

**Since last time** (`<old-sha>..<sha>`):

- Fixed: your comment on [file.py:42](/abs/checkout/path/file.py#L42), in one line.

| ID | Label | Location | Title |
| --- | --- | --- | --- |
| F1 | Nit | [file.py:42](/abs/checkout/path/file.py#L42) | Title that names the defect in plain words |

### F1 · Nit · Title that names the defect in plain words

- **ELI5:** The shop closes at 5, but the sign on the door says 6. Nobody notices until someone turns up at 5:30.
- **What's wrong:** `is_open()` compares against `CLOSE_HOUR`, but the banner has its own copy of the hour.
- **How likely:** only when the hours change, which has happened twice this year (`git log -S CLOSE_HOUR`).
- **Comment** for [file.py:42](/abs/checkout/path/file.py#L42):

````markdown
nit: the banner hardcodes the closing hour, so it goes stale when `CLOSE_HOUR` changes. Could it read the constant instead?
````

## Worth asking

- Does this belong in [shared.py:7](/abs/checkout/path/shared.py#L7) if only one page uses it?

Slack: :eyes: on <permalink>

Worktree: `<path>` · 12 finished review worktrees, say "clean up" to remove them
`````

- **First line:** Approve, Comment, or Request changes, with the reason.
- **F sections:** one for every finding, nits included, each with its own **ELI5**, **What's wrong**, **How likely**, and **Comment**.
- **ELI5:** explains that one finding, not the PR, in one to three sentences: an everyday comparison or a short story of what goes wrong. No code names or jargon.
- **What's wrong:** one or two sentences with the real names from the code. Add the mechanism instead of repeating the ELI5, and name any other place with the same bug.
- **Comment:** for a line that shows in the PR's diff. If the faulty line is not in the diff, use the nearest line that is and name the real one in the text.
  - Nits and Pre-existing start with exactly `nit:` and a space, lowercase, never bold, with nothing between `nit` and the colon. Pre-existing says later in the text that the issue was there before. Important gets no prefix.
  - Say what happens, then the fix, in 70 words or fewer before any code. No field labels and no mention of Claude.
  - Use a GitHub `suggestion` block when the fix replaces exactly the commented lines, otherwise a small diff. Keep the four-backtick outer fence so the comment copies in one piece.
- **With `--fix`:** end each F heading with `fixed` or `skipped: <why>`.
- Leave out **Since last time** unless this is a re-review, and **Worth asking** when there is nothing to ask. The `Slack:` line appears only when step 2 ran; when it reacted to nothing, write `Slack: skipped (<reason>)`. The `Worktree:` line appears only when step 1 ran. Get its count with one `gh pr list --state all --limit 1000 --json number,state` call matched against `git worktree list`, and leave the count out when it is 0.
