---
name: review-spec
description: Review a freshly written spec against the planning session behind it - the journal log, its decision map, and the codebase - and fix what the spec misses or gets inconsistent, without reopening settled decisions. Use after to-spec publishes a spec, or when the user asks to check a spec before breaking it into tickets. Not for reviewing code, a PR, or a plan still being shaped.
---

# Review Spec

Check that the spec carries the plan the user agreed, completely and consistently, before it is broken into tickets. The review fixes the spec; it never changes a settled decision. When a settled decision and the spec disagree, the spec is wrong.

## 1. Gather the inputs

Find the spec (the issue, file, or OpenSpec change directory `to-spec` just published, or the one the user names) and the journal log of the planning session, so the reviewer can compare them. Done when you hold the spec reference and the log path, or know there is no log; then the review runs on the spec and the repo alone and skips the map checks.

When the spec is an OpenSpec change, read `../to-spec/references/openspec.md` first and give the subagent its node-to-artifact table: it replaces the map comment's section mapping, and the change's artifacts are the spec sections.

## 2. Run the review

Dispatch one subagent with a fresh context window, so the review is not anchored on the conversation that wrote the spec. Give it the spec reference, the log path, and the checks below, and nothing from the conversation. For a large spec, split the checks across several subagents and merge their findings. When you cannot start subagents, run the checks yourself, reading only the spec, the log, and the repo.

The checks:

- **Coverage**: every node of the log's `## Decision Map` appears in the spec section its type maps to (the map's comment gives the mapping), and every `left` node in the list of decisions left to implementation.
- **Session gaps**: everything the log's Decisions and Key Findings record that bears on the spec appears in it, including the reasons an implementer needs and the scope items ruled out.
- **Consistency**: the spec agrees with the log, with itself, with `GLOSSARY.md` terms, and with ADRs in the area it touches.
- **Contracts**: every seam that more than one slice relies on has a settled contract in the spec, with every part the "design-contracts" skill lists. Sketch the slices from the spec when it has no breakdown.
- **Settle-now gaps**: no decision the spec leaves open, or leaves unstated, is a settle-now decision as "design-contracts" defines it.
- **Verifiable**: each user story and acceptance criterion can be checked by a test or a demo.

Each finding names the spec section, what is missing or inconsistent, its evidence (a log entry, a map node, a glossary term, an ADR, a code path), and the proposed fix. Done when every check has run on the whole spec and each one has findings or an explicit "nothing found".

## 3. Fix the spec

Present the findings to the user, grouped by check. Sort each into one of three kinds:

- **Spec fix**: the spec misses or misstates what was settled. Propose the edit.
- **New decision**: the plan never settled it, and it is a settle-now decision. Ask it in the grilling question format, with your recommended answer.
- **Problem with a settled decision**: a check shows a settled decision clashing with an ADR or the code. Keep the decision in the spec and record the problem under the spec's Further Notes, for implementation to handle.

Apply the fixes the user approves to the published spec, and log new decisions in the journal and its decision map. Done when every finding is fixed, settled by the user, or dismissed by the user.
