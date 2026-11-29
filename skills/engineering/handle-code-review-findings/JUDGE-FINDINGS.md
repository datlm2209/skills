# Judge Findings

How to judge review findings and act on them, shared by the "handle-code-review-findings" and "handle-pr-comments" skills. A finding is one problem a reviewer reports: a code-review finding or a PR review comment.

## Scope

Judge every finding against the outcome the change promises: the ticket, spec, or PR description behind it. Without that outcome you cannot tell a real fix from drift, so find it first.

## Verdicts

Give each finding exactly one verdict and a one-line reason. Judge it on its merits and confirm it against the current code; these criteria inform the call, they do not replace it.

- **Fix**: the problem is real, likely to happen in practice, worth the change, and the fix keeps the change on its spec.
- **Reject**: the fix would make the change drift from what its spec expects, or the problem is too small to gain anything.
- **Defer**: the problem is real but outside the change's scope: code or behaviour the spec does not ask for and the change did not cause, such as a bug that was already there.
- **Escalate**: the problem is in scope, but fixing it would change a settled decision, a contract, or the spec's scope, or the fix is a settle-now decision as the "design-contracts" skill defines it. Only the user can make that call.
- **Already handled**: the current code no longer has the problem.

## Fix

Load the "lean-change" skill before you change any code. Make the fixes, run the repo's checks that cover the changed code, then load the "commit-changes" skill and commit.

Done when every fix is committed and you know which commit SHA fixed each finding.

## Follow-up issues

For each deferred finding, create an issue on the project issue tracker with the label `follow-up`. Create the label first when the tracker does not have it.

- Title: one short sentence that names the problem.
- Body: a link to where the finding came from (the review comment, the PR, or the ticket), the finding quoted, why it was deferred, and the proposed scope.

Done when every deferred finding has an issue reference.
