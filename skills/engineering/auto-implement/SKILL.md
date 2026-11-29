---
name: auto-implement
description: "Implement one ticket, then review and fix it in a loop until the review is clean, and open a draft PR."
argument-hint: "<ticket> [--max-rounds N]"
disable-model-invocation: true
---

# Auto Implement

Build one ticket and get it through code review without the user in the loop, stopping for them only when a review finding would change what they already settled.

## 1. Implement

Follow every section of [TICKET-IMPLEMENTATION.md](../implement/TICKET-IMPLEMENTATION.md). Record the commit the ticket's branch started from: it is the fixed point every review round diffs against, so a review sees this ticket's work and nothing older on the branch.

Done when the ticket is committed and you hold its starting commit.

## 2. Review and fix in a loop

Load the "loop" skill with:

- **Desired outcome**: a review round leaves no finding with a fix verdict.
- **Stop condition**: a finding is escalated, as the "handle-code-review-findings" skill defines it.
- **Round limit**: the `--max-rounds` argument or the limit the user states in words, 3 by default.

Each round:

1. Load the "code-review" skill. Give it the starting commit as the fixed point, the absolute path of the repo or worktree, the branch name, and the ticket and spec. Have every axis subagent start with a fresh context window in that path, and carry in each axis brief the findings rejected in earlier rounds with their reasons, so they are reported again only with new evidence.
2. Load the "handle-code-review-findings" skill on the report.

Done when the loop has ended and you know why.

## 3. Finish

When the loop ended on its desired outcome, push the branch and open a draft PR against the base the ticket's branch started from, with a body written by the "pr" skill. A draft PR asks no one for a review until the user marks it ready.

When it ended any other way, open no PR. Report why it ended and the findings still open.

Either way, report the commits, the follow-up issues created, and the rejected and nit findings left unfixed.
