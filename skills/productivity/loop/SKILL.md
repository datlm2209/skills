---
name: loop
description: "Run a piece of work in repeated rounds until a checkable desired outcome holds, a stop condition fires, or a round limit is reached. Use when the user or another skill asks to loop, iterate, or repeat work until some outcome is met. Not for a task done in one pass."
---

# Loop

Repeat a round of work until the desired outcome holds. A loop without a checkable outcome never knows when it is done, so it either stops too early or never stops.

## Before the first round

Pin down three things from the request or the skill that loaded this one:

- **Desired outcome**: a state you can check yourself after each round, such as "the suite is green" or "a review reports no finding to fix".
- **Stop conditions**: the situations in which you stop and ask the user instead of going on.
- **Round limit**: the most rounds to run.

When the desired outcome is missing or cannot be checked, refuse to start: say why, propose a checkable outcome, and wait for the user to confirm it. When stop conditions or the round limit are missing, propose them with the outcome.

Done when all three are stated.

## Each round

Do the round's work, then check the outcome, then check the stop conditions. Carry what earlier rounds learned into the next one, so a round does not redo or undo settled work.

Stop when the outcome holds, when a stop condition fires, when the round limit is reached, or when a round makes no progress toward the outcome. Report which of these ended the loop, the outcome's state, and what each round changed.
