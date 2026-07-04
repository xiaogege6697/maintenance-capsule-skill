---
name: maintenance-capsule
description: Create, audit, or refresh a repository-local maintenance capsule using a goal-oriented narrow-waist structure. Use when the user says 维护胶囊, 项目胶囊, 保存项目, 保存项目上下文, 保存当前项目状态, 固定项目, 固定项目风格, 固定当前项目状态, 项目封存, 项目交接, 换窗口继续, 以后方便维护, 稳定风格, 维护升级, or asks to preserve a project across windows/models/environments, create or refine GOAL.md and repository AGENTS.md, reduce bloated project rules, or prepare a repository for future maintenance. Treat requests to save, preserve, or stabilize a project for later continuation as capsule requests by default; do not trigger on the word 固定 alone, or merely because the user asks for ordinary code maintenance or a bug fix.
---

# Maintenance Capsule

Build the smallest repository-local context that lets a fresh agent recover the project goal, preserve essential identity, and verify changes without prescribing the implementation.

## Choose a mode

- **init**: The repository has no capsule. Inspect it and create the minimum useful capsule.
- **audit**: A capsule or project instructions exist. Find duplication, stale facts, contradictions, and implementation-level overconstraint; remove what does not change decisions.
- **refresh**: The project goal, architecture, or stable baseline changed. Update the capsule to describe the new truth instead of appending history.

Infer the mode from the request and repository. Do not ask when the evidence makes the choice clear.

## Inspect before writing

Read the real repository first:

1. Check Git status and preserve unrelated user changes.
2. Read existing repository instructions, README, primary entry points, tests, and deployment configuration.
3. Inspect current outputs or interfaces when user-visible correctness matters.
4. Identify the source of truth for facts that can drift.
5. Distinguish enduring intent from temporary state and implementation detail.

Do not create a capsule from the user's prompt alone when the repository can answer the question.

## Apply the narrow waist

Keep only four cross-environment invariants:

1. **Goal**: What outcome must the project create, and for whom?
2. **Boundaries**: What truths, non-goals, safety limits, or identity must not be lost?
3. **Evidence**: What observable checks prove improvement or regression?
4. **Current baseline**: What stable artifact, version, or live target is the comparison point?

Leave implementation choices open unless a specific path is required for safety, compatibility, or deterministic correctness.

## Create the minimum capsule

Default to only:

```text
GOAL.md
AGENTS.md
one observable baseline when it materially improves verification
```

### GOAL.md

Keep it concise and decision-bearing. Include:

- one-sentence project goal;
- 3–5 success criteria;
- the smallest set of narrow-waist boundaries;
- an upgrade method that changes one primary variable per iteration;
- project-specific acceptance evidence;
- the current stable baseline, if one exists.

For comparisons, use **improved / unchanged / regressed + evidence**. Avoid numeric scores without a calibrated scale. Require critical identity and engineering quality not to regress, and require at least one evidenced improvement before release.

### AGENTS.md

Keep repository instructions shorter than the goal document. It should:

- tell agents to read `GOAL.md` and inspect current reality first;
- protect source-of-truth and safety constraints;
- require scoped changes and real verification;
- preserve the user's commit, push, deployment, and destructive-action boundaries.

Point to `GOAL.md`; do not duplicate it. Prefer 4–7 rules.

### Observable baseline

Choose evidence by project type:

- UI: one approved screenshot or rendered artifact;
- API: contract tests and representative HTTP responses;
- CLI: golden commands and outputs;
- data pipeline: audit report or small golden dataset;
- library: public API tests;
- documentation: representative reader questions and expected answers.

Reuse verified artifacts when available. Do not manufacture a baseline merely to satisfy the structure. Add multiple baselines only when each protects a materially different risk.

## Audit by deletion

For every capsule statement, ask:

- Does it change a future decision?
- Is it enduring rather than temporary?
- Is it already enforced by code, tests, or Git?
- Does it duplicate another rule?
- Does it protect an outcome, or merely freeze an implementation?

Delete or merge statements that fail these tests. Do not add directory blueprints, handoff files, changelogs, or process checklists by default. Add them only when project complexity creates a demonstrated recovery problem.

When existing files would be semantically overwritten, present the intended diff before editing unless the user explicitly authorized direct execution.

## Refresh without accumulation

After a milestone:

1. Re-check the repository and external source of truth.
2. Replace stale current-state facts; do not preserve them as history in the capsule.
3. Update the baseline only after the new result is accepted.
4. Keep project history in Git, releases, or dedicated decision records—not in `GOAL.md`.
5. Re-run the deletion audit and validation.

## Completion check

Before handing off:

- verify a fresh agent can identify the goal, boundaries, evidence, and baseline;
- confirm implementation freedom remains explicit;
- run relevant project validation;
- show the capsule diff and what was removed;
- do not commit, push, deploy, tag, or overwrite existing files beyond the user's authorization.
