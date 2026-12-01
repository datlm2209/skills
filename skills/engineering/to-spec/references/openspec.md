# Spec as an OpenSpec change

In an OpenSpec repo, the change directory is the spec. It replaces the issue, the template, and the triage label. The repo's tasks file replaces "to-tickets", so do not offer it.

## Write the change

The repo's schema decides the artifacts, their order, and their templates. Look them up with the OpenSpec CLI (`openspec --help`; `openspec instructions <artifact> --change <name>` prints each template and the repo's rules for it) instead of assuming them. Name the change in kebab-case after the goal, and create it with the CLI.

Fill each artifact from the plan. With the default `spec-driven` schema, place each Decision Map node type like this:

| Node type | Artifact |
| --- | --- |
| `goal`, `scope` (out and deferred items too) | `proposal.md` |
| `requirement`, `business` | `specs/<capability>/spec.md`, as a Requirement with Scenarios |
| `contract` | the spec when a caller sees it, otherwise `design.md` |
| `technical` | `design.md`, under Decisions |
| `testing` | `design.md`, under a Testing section, and the verification of each task |
| `left` | `design.md`, under a "Left to implementation" section |

For a custom schema, place each type in the artifact whose template asks for that kind of content.

Write `tasks.md` as vertical slices, blockers first, each task naming its verification at an agreed testing seam.

Done when every artifact the schema requires exists, every map node appears in its artifact, and `openspec validate <name> --strict` passes.

## Review

"review-spec" treats the change directory as the spec. It uses the table above for the coverage check, and records a problem with a settled decision in `design.md` under Risks or Open Questions instead of Further Notes.
