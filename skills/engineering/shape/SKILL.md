---
name: shape
description: Shape a feature, change, or loose idea into agreed decisions ready for a spec, through rounds of grilling on problem, goal, scope, and design, logged as a decision map that carries the plan across sessions. Replaces grill-with-docs and wayfinder.
argument-hint: "[<idea> | <journal log path>]"
disable-model-invocation: true
---

# Shape

Turn a request into decisions the user has agreed, complete enough to write a spec from. Load the "grilling" skill and run its rounds, and load the "domain-modeling" skill so terms and ADRs are captured as they settle. This skill adds where to aim the questions, which decisions to settle, how to log them, and when planning is done. Business and technical questions share one design tree.

Given a journal log path, continue that plan: load the "journal" skill with the path, then resume from the log's decision map and Open Questions.

## Glossary

**Problem**: what goes wrong today, for whom, in the user's words.

**Goal**: the outcome that marks success, with criteria a test or demo can check. _Avoid_: destination.

**Scope**: what the goal needs (in), what it does not (out), and what waits for later work (deferred).

**Decision**: an answer the user settled. A fact is not a decision: find facts yourself.

**Left decision**: a decision the user agreed to hand to implementation. It is settled, and the spec lists it as the implementer's to make.

**Blocked question**: an open question whose wording holds for every possible answer to the question it depends on. Only its answer waits.

**Fog**: an area you know must be decided but cannot yet phrase, because the question's wording changes with the answer to an open question. Test: if writing the question forces you to assume an answer still open, it is fog. Writing it as a question anyway settles that answer silently.

**Branch**: an open question that either has fog depending on it, or needs work outside the conversation (a prototype the user must try, a run on a real host, a person to ask). Research is not a branch: a subagent does it within the session.

## Aim the questions

Settle in this priority: problem, goal, scope, then the solution (behaviour, contracts, technical design). It is a priority, not a sequence of phases: check a technical fact early when it decides whether the goal is feasible, and move scope when a new constraint turns up. When the request already states problem, goal, and scope, confirm them in one round instead of asking again.

Before going deep on the solution, compare the codebase today with the goal: what exists and can be reused, what must change, what is new, and what conflicts with an ADR. Use a subagent for the survey, or survey yourself when you cannot start one. The gap and its risk set how much design the plan needs. A small gap that touches data integrity, security, or concurrency still needs depth.

When the goal holds several outcomes that can each be verified on its own, ask the user whether to split them into separate specs.

## Settle or leave

Load the "design-contracts" skill. Before a candidate question enters the frontier, judge whether it is a settle-now or a leavable decision, as that skill defines them. A leavable one becomes a proposed left decision, shown in the convergence round, not a question for now.

Run the Design It Twice comparison from "codebase-design" only when the user asks for it.

## Log the decision map

Load the "journal" skill. Once the first decision settles, add a `## Decision Map` section to the log after `## Decisions`, starting with the comment below. The comment carries the rules, so "to-spec", "review-spec", and a later session can read the map without this skill:

````markdown
## Decision Map

<!-- Kept by the "shape" skill. One node per settled decision: ID["type: what was settled"]. Declare nodes first, then edges A --> B where B builds on A. Reshape freely; dropped and superseded decisions stay out. Spec section per type: goal = Problem Statement and Solution; scope = Solution and Out of Scope; requirement = User Stories; business, contract, technical = Implementation Decisions; testing = Testing Decisions; left = decisions left to implementation. -->

```mermaid
flowchart TD
  G1["goal: ..."]
  R1["requirement: ..."]
  G1 --> R1
```
````

- One node per settled decision, left decisions included. The label says what was settled in a few words, quoted so brackets and colons do not break the syntax. The rationale stays in the log's Decisions.
- Types: `goal`, `scope` (out and deferred items too), `requirement` (behaviour a user or caller sees), `business` (a domain rule or invariant), `contract` (agreed behaviour at a seam), `technical`, `testing` (a seam the tests run at), `left`.
- Draw `A --> B` when B was decided on the basis of A.
- Reshape after each round: merge, split, relabel, and rewire nodes so the map shows the plan as it stands, not the order it was settled in. Keep the ID of every node that survives.
- Dropped and superseded decisions stay out of the map; the journal keeps their history.

Open questions stay in the log's Open Questions: a blocked question with `← depends on <node or question>`, fog tagged `[fog]` with what it depends on, a branch tagged `[branch]`.

## Checkpoint

Run a checkpoint after the first breadth-first round, and again after each branch resolves. Sort every open question into frontier, blocked, fog, or branch, and turn into questions any fog that the latest answers let you phrase.

- No branch: keep grilling in this session to the end.
- A branch: propose working it in its own session. The user clears the context and invokes this skill with the log path. The user decides.

## Converge

Planning is done when all of these hold:

- Problem, goal, scope, and acceptance criteria are agreed.
- One feasible solution meets the requirements.
- Every settle-now decision is settled.
- Contracts are settled, as "design-contracts" defines it. Sketch the slices from the requirements to find the seams that more than one slice uses.
- The testing seams are proposed: the highest seams the tests can run at, existing ones before new ones, as few as possible.
- No open question or fog would leave the implementation unsafe or unverifiable.

This replaces the grilling stop of an empty frontier: leavable questions stay unasked. Then run a convergence round in the grilling format: the goal and scope as agreed, the testing seams, and every decision you propose to leave to implementation, each of which the user may pull back into the tree. Say that confirming the round agrees the seams, which no later skill asks about again, and starts the spec. Log each confirmed seam as a `testing` node.

The user's agreement to an ordinary round settles that round's questions only. When the user answers the convergence round with input that reshapes the tree, as "grilling" describes, the round is not confirmed: reshape the map, keep grilling, and run a fresh convergence round once the conditions above hold again. When the user confirms the convergence round, load the "to-spec" skill.
