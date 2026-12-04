---
description: Run the built-in code-review, then re-present its findings as F1, F2, ... with label, example, failure, evidence, and fix. Same arguments as /code-review.
disable-model-invocation: true
---

Follow this workflow:

0. **Check out the target head.** Only when the target is a PR number or a branch; with no target or a path target, skip to step 2. The built-in reads surrounding files from the working tree, so this must finish before step 2.
   - Resolve the SHA in one Bash call so no other fetch can overwrite `FETCH_HEAD` in between. PR: `git fetch origin pull/<n>/head && git rev-parse FETCH_HEAD`. Branch: `git fetch origin <branch> && git rev-parse FETCH_HEAD`; if a local `<branch>` exists and `FETCH_HEAD` is an ancestor of it (`git merge-base --is-ancestor FETCH_HEAD <branch>`), use the local SHA instead so unpushed commits are reviewed. A branch with no remote copy uses its local SHA.
   - `<git-common-dir>` is `git rev-parse --path-format=absolute --git-common-dir` and `<main-root>` is its parent, so both point at the main checkout even when this session starts in another worktree.
   - `<slug>` is the head branch name with each run of characters outside `A-Za-z0-9._-` replaced by `-`. For a PR, get the branch from `gh pr view <n> --json headRefName -q .headRefName`, only when no worktree matches.
   - Path: for a PR, the one entry in `git worktree list --porcelain` under `<main-root>/.claude/worktrees/` named `pr-<n>` or `pr-<n>--*`, skipping `prunable` entries; if several match, stop and list them. With no match, `pr-<n>--<slug>`, or `pr-<n>` if `gh` fails. For a branch, the same lookup for `pr-<slug>-review`.
   - No worktree there: `git worktree add --detach <path> <sha>`. Never check out the branch by name and never create a branch. If `git worktree add` fails because the path exists, stop and report it.
   - Worktree there: if `git -C <path> status --porcelain` shows changes, stop and ask. Else if its HEAD is not `<sha>`, run `git -C <path> checkout --detach <sha>`. Else reuse it.
   - If `git -C <main-root> check-ignore -q .claude/worktrees/` fails, append `.claude/worktrees/` to `<git-common-dir>/info/exclude`.
   - Move this session into it with the `EnterWorktree` tool, `path: <path>`, not `cd`, so the session is filed under the worktree and resumable from its window. Confirm with `pwd`. Run step 1 and every later step, including "expand F2", from there.
   - Open it: `code -n <path>`. If `code` is not on `PATH`, skip this and say so.
   - Create or sync no `uv` env unless a test must run; then `uv sync` only the touched sub-project inside the worktree.
1. **React in Slack.** Only when the target is a PR number, or a branch where `gh pr view <branch> --json url` finds an open PR, and the Slack MCP tools are available; otherwise skip to step 2. Add only the `eyes` reaction: never add any other emoji and never remove a reaction, including my own.
   - `<url>` is the PR URL without `https://`, from `gh pr view <n or branch> --json url -q .url`; `<n>` is its number and `<repo>` the repo name without the owner.
   - Search with `slack_search_public_and_private`, `include_bots: true`, keywords `"Review Required"` and `"<url>"`. Keep `[BOT]` results whose text starts with `[Review Required] <repo> (#<n>)`.
   - Confirm each with `slack_read_thread`: the parent's sender must be `PR Ready for Review`. Ignore GitHub app posts, people's posts, and reminder roundups.
   - Exactly one left: `slack_add_reaction` with `eyes`. None, several, or a failed call: react to nothing and record why for the `Slack:` line. Never let this step stop the review.
2. **Run the review.** Invoke the `code-review` skill with these arguments, unchanged: `$ARGUMENTS` (none if that is empty). It runs in the background; do nothing else until its findings arrive. If it fails or times out, say so and stop; do not review the diff yourself. If its instructions load into this turn instead, follow them, including the `ReportFindings` call, then continue here: I asked for the report in step 5, so print it even though the skill says not to print findings as text.
3. **Check every finding yourself.** Read the cited lines, their callers, and their tests until you can fill in every field of the layout from the code. Do not start subagents or another review. With `--fix`, check against the working tree after the built-in's edits. If a finding does not hold, leave it out of the F list and add a `Dropped on re-check:` line under the table with its location and the evidence that rules it out.
4. **Label and number.** `Important`: a bug a reviewer should block on. `Nit`: real but minor, including cleanups. `Pre-existing`: real, but the faulty lines predate the reviewed diff (check the diff or `git blame`), even when the diff touches the same function. Order Important, then Pre-existing, then Nit, keeping the built-in's order within each label, and number them F1, F2, ... in that order.
5. **Report** in the layout below. First relay any one-line notice the built-in opened with (reused effort level, `--max-findings`, what `--comment` posted). With no findings, say so in one line with the branch and short SHA, then the `Slack:` line if step 1 ran and the worktree line if step 0 ran, and stop. After step 0, the SHA is the fetched head SHA, and with `--fix` say the edits are uncommitted in the worktree, not pushed. This report is local output: never post it anywhere, even with `--comment`.
6. **Expand on request.** When I say "expand F2", go deeper on that finding only, in this session: the full call path, the evidence, and a draft fix as a diff.

**Layout.** Link targets are absolute paths into the reviewed checkout (the worktree after step 0), since its VS Code window resolves relative links against a different root. Link text stays short. The line under each heading has the link, the built-in's category if it gave one, and its verdict (Confirmed or Plausible); when it gave no verdict, write `Re-checked: Confirmed` (you traced it in the code) or `Re-checked: Plausible` (credible, not proven) instead, so the source is clear. With `--fix`, end that line with `fixed` or `skipped: <why>`. Leave out **Same issue at** when the bug appears only once.

```markdown
**2 Important**, 1 other · `<branch>` at `<12-char SHA>` · `<target>` · <level>

| ID | Label | Location | Title |
| --- | --- | --- | --- |
| F1 | Important | [path/file.py:42](/abs/checkout/path/file.py#L42) | Title that names the defect in plain words |

### F1 · Important · Title that names the defect in plain words

[path/file.py:42](/abs/checkout/path/file.py#L42) · correctness · Confirmed

- **Claim:** what the code does today and why that is wrong.
- **Example:** a concrete input, row, or call sequence that triggers it.
- **Failure scenario:** what then happens (wrong rows, crash, lost data) and who is hit (tables, TPIDs, envs, consumers).
- **Evidence:** `path/file.py:42` what it shows; `path/other.py:7` what it shows.
- **Same issue at:** `path/file.py:90`.
- **Suggestion:** the specific change, then any alternative you rejected and why.

---

- F1 · Important · Title that names the defect in plain words

Say "expand F2" to dig into one finding in this session.

Slack: :eyes: on <permalink>

Worktree: `<path>` · remove with `git worktree remove <path>`
```

The `Slack:` line appears only when step 1 ran; when it reacted to nothing, write `Slack: skipped (<reason>)`. The `Worktree:` line appears only when step 0 ran. Never remove the worktree yourself, and never call `ExitWorktree` with `remove`.
