---
name: park-plan
description: Park an unfinished planning session as a `todo` ticket in the project issue tracker, recording what you were planning, where you stopped, the session to resume, and the journal log in use. Add an optional note after the name for your next step. Shows you the ticket before creating it.
argument-hint: "[note for the next step]"
disable-model-invocation: true
---

# Park Plan

Record a planning session the user must stop before it is done, so they can pick it up cold days later. The ticket is a bookmark: it points back to the session and the journal log, which hold the detail.

The issue tracker and triage labels should have been provided to you. If not, tell the user to run the "setup-hungnguyen-skills" skill and stop.

## 1. Confirm there is a plan to park

Check that the conversation holds planning still in progress: a feature, change, or idea being shaped into decisions. When it holds only debugging, questions, or finished work, tell the user this skill is for unfinished planning, suggest the "to-todo" skill, and stop.

## 2. Gather the bookmark facts

Collect each fact below, so the ticket lets the user resume without searching. Done when each one has a value or is marked not available.

- **Session id**: read it from the environment. Claude Code sets `CLAUDE_CODE_SESSION_ID`. Codex sets `CODEX_SESSION_ID`; fall back to `CODEX_THREAD_ID`. Pi sets `PI_SESSION_ID`.
- **Resume command**: `claude --resume <id>`, `codex resume <id>`, or `pi --session <id>`. Pi looks up the id among the current directory's sessions first, so the ticket also gives the directory to run it from.
- **Session name**: include it only when the user set one. Claude Code and Codex also resume by name; Pi does not.
- **Where**: repo path, branch, the planning skill in use (such as "shape"), and the current step, such as the open grilling round or the hand-off still to run.
- **Journal log**: the log path, when the session is logging with the "journal" skill. Look for it in the conversation, or in this session's entry in `.journal-log/status.json`.

## 3. Draft the ticket

Title: `[Paused plan] <topic>`.

Body, with these sections in order:

- **Planning**: the goal and a few sentences on what is being planned.
- **Where it stopped**: the facts from step 2 under Where.
- **Settled**: the main decisions.
- **Open**: the unanswered questions, including any round the user has not answered yet.
- **Next step**: the first thing to do on return. Put the user's note here when they typed one after the skill name.
- **Session**: agent, session id, session name if set, and the resume command with the directory to run it from.
- **Journal log**: the log path and how to continue it: load the planning skill with the log path (for "shape", pass the path as its argument), or load the "journal" skill with it. Leave this section out when there is no log.
- A closing line: close this ticket once the plan has resumed or its spec is published.

When a journal log exists, keep Settled and Open to a short summary, because the log holds the detail.

## 4. Approve and create

Show the user the title, body, and label, and create the ticket only after they approve. Apply the tracker label mapped to `todo` in the triage labels file, and create that label first if the tracker does not have it yet. Done when the ticket exists and the user has its link or path.
