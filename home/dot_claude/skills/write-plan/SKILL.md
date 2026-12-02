---
name: write-plan
description: Write or update the plan for a ticket or non-trivial change at `~/scratch/plan_<branch>.md`, for review before any code is edited. Use when starting a ticket or a multi-file change, when the user asks for a plan, or when saving an approved plan-mode plan.
---

# Write plan

## Where

`~/scratch/plan_<branch>.md`, with slashes in the branch name replaced by `-`. Create `~/scratch` if missing. If still on the default branch, create the work branch first so the file name means something. If the file exists, update it rather than starting over.

## Format

Title it `# <TICKET> plan: <what it delivers>`, then include the sections that apply:

- **Scope line:** the PR, branch, and base commit, plus what stays out and which ticket owns it.
- **Decisions for me:** each open choice with your recommendation and the reason. The rest of the plan assumes the recommendation. Once I decide, record it with the date and drop the alternatives.
- **What ships:** the files or layout to add or change, the version bumps, and anything deliberately left unchanged.
- **Design:** the details I need to review, such as interfaces, rules, and examples of the output. Cite evidence you checked (a file and line, a command and its result) instead of assuming.
- **Checks before building:** quick checks of assumptions that would change the design if they fail, and the fallback for each.
- **Steps:** an ordered list. Strike through each step when done and note the result.
- **Testing:** the specific cases, what counts as a pass, the cost or time if it's significant, and where the results go.
- **Out of scope:** with the ticket that owns each item.

Write it for review: specific, no filler, no restating the ticket.

## After writing

Give me the path and the open decisions, then wait for approval before editing code. Keep the file current: when the approach changes, a decision lands, or a check settles, update it and tell me.
