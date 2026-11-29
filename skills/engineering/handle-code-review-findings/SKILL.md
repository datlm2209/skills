---
name: handle-code-review-findings
description: "Judge the findings of a code-review report, fix the ones worth fixing, open follow-up issues for out-of-scope ones, and stop to ask the user when a fix would change a settled design. Use after the code-review skill reports findings on local changes, or when the user asks to fix or address code-review findings. Not for review comments on a GitHub PR."
---

# Handle Code Review Findings

Act on every finding of a code-review report without waiting for approval, except where a fix would change what the user already settled. Follow [JUDGE-FINDINGS.md](JUDGE-FINDINGS.md) for the verdicts, the fix, and follow-up issues.

## 1. Judge every finding

Find the ticket or spec the reviewed change implements; the report's Spec section or the commit messages usually name it. Then give every finding a verdict, reading the code-review severities this way:

- 🔴 must: fix every one the code confirms, unless it is out of scope or needs escalating.
- 🟡 should: fix only when it meets the Fix criteria; otherwise reject it.
- 🔵 nit: leave it unfixed and list it in the report.
- ❓ q: answer it by reading the code. Grade it again as 🔴 or 🟡 when it is a real problem, escalate it when only the user can decide, and reject it otherwise.

Done when every finding has one verdict and a one-line reason.

## 2. Escalate before fixing

When any finding is escalated, stop before changing code: show the verdict table and ask each escalated question, saying what each answer leads to. Fixes made first could be wasted by the user's answer.

Done when no finding is escalated, or the user has answered every escalated question.

## 3. Fix and defer

Fix every finding with a fix verdict, and open a follow-up issue for every deferred one.

Done when every fix is committed and every deferred finding has an issue reference.

## 4. Report

Show one table, one row per finding: a number, its location, its severity, a short summary, the verdict, the reason, and the commit SHA or issue reference. List the rejected findings with their reasons separately, so a later review round can be told not to report them again.
