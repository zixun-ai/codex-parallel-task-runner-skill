---
name: parallel-task-runner
description: Turn a complex request into a concrete execution brief, define completion criteria, split the work into independent parallel agent goals, coordinate bounded workstreams, synthesize their results, and verify the final outcome. Use when the user asks to solve a task with parallel agents, parallel goals, delegated workstreams, or concurrent research, design, implementation, and testing.
---

# Parallel Task Runner

Turn a complex request into coordinated parallel work without losing ownership of the final result.

## Choose the Mode

- Use `run` by default: plan, dispatch, synthesize, and verify.
- Use `plan-only` when the user asks only for a parallel execution plan.
- Work directly when the task has fewer than two genuinely independent workstreams. Do not manufacture parallelism.

## Build the Execution Brief

Translate the request into a compact brief:

```text
Build or deliver:
Environment:
Required outcomes:
Important behavior:
Quality bar:
Constraints:
Final artifact:
Verification:
```

Fill every field from the request and current project context. Make conservative inferences when safe. Ask one concise question only when missing information would materially change the result or create risk.

## Define Done

Before dispatching work, state:

- the top-level objective;
- concrete completion criteria;
- the expected final artifact or answer;
- the evidence required to prove completion.

Create or update a goal and working plan when goal or planning tools are available. If a goal already exists, continue under it instead of creating a competing objective.

## Design Parallel Workstreams

Split the task only where work can proceed independently. Useful workstreams include:

- requirements and source analysis;
- architecture or data design;
- UI and interaction design;
- implementation of separate files or modules;
- content, examples, or documentation;
- tests, edge cases, and verification.

For every delegated workstream:

- assign one bounded deliverable;
- define file or decision ownership;
- avoid overlapping edits;
- include the relevant context and constraints;
- tell coding agents they are not alone in the codebase and must preserve others' changes;
- specify verification expected from that workstream.

Use this prompt shape:

```text
/goal [ONE CLEAR SUBGOAL]

Context:
[Execution brief and relevant constraints.]

Deliverable:
[Specific output needed by the main agent.]

Ownership:
[Files, modules, research scope, or decisions owned by this agent.]

Boundaries:
[Areas to avoid and changes not authorized.]

Verification:
[Checks or evidence the agent must return.]
```

Dispatch independent workstreams concurrently when multi-agent tools are available. Use the fewest agents that produce a real speed or quality gain.

## Coordinate and Synthesize

The main agent remains responsible for the final outcome.

As results return:

1. Compare each result with the source context and completion criteria.
2. Resolve conflicting recommendations explicitly.
3. Verify unproven claims before relying on them.
4. Integrate only changes that fit the user's scope.
5. Preserve existing work and avoid unrelated refactors.
6. Run the smallest reliable checks that prove the whole result works.

Do not present disconnected agent outputs as the final result. Produce one coherent artifact or answer.

## Completion Gate

Before reporting completion, confirm:

- every explicit requirement is represented in the final result;
- delegated work was integrated rather than merely collected;
- no required workstream remains unfinished;
- the final artifact exists in the expected location;
- verification covers the full requested scope;
- limitations or unresolved risks are stated precisely.

## Final Response

Lead with the completed outcome. Briefly state what was produced, what was verified, and any remaining limitation. Keep internal orchestration details out of the response unless the user asks for them.
