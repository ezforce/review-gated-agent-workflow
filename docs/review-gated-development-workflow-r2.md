# Review-Gated Development Workflow R2

Date: 2026-05-07

Status: canonical generic workflow.

This document defines a project-agnostic review-gated development workflow for
AI-assisted software projects. It is designed for long-lived projects where
multiple agents may draft plans, review designs, implement code, and validate
results across many sessions.

## 1. Core Principles

### 1.1 Small Independent Units

Each PR, phase, or task should deliver one coherent capability or one bounded
group of tightly related changes.

Prefer:

- one feature branch per feature or phase;
- branches based on the current integration baseline;
- minimal dependency between active branches;
- explicit "not in this PR" language;
- deferring adjacent high-blast-radius work.

Avoid:

- bundling unrelated config, runtime, RPC, schema, consensus, docs, and cleanup
  work;
- building long stacks of dependent branches when independent branches are
  enough;
- mixing refactor and behavior change without a reviewed reason;
- changing operator guidance without matching docs.

Dependency rule:

> A branch may depend on a prior branch only after that prior branch is merged
> into the integration baseline, unless the dependency is explicit in the
> preflight and accepted by review.

### 1.2 Review Is A Gate

Reviews are binding gates, not commentary. Each review must end with a decision:

- accepted / ready;
- accepted with required edits;
- ready after edits;
- not ready / may not start;
- may merge / may not merge.

Work must not move past a gate while unresolved P1 or blocking P2 findings
remain.

### 1.3 Source Facts Must Be Verified

Reviews must verify factual claims against the current tree, tests, schemas,
docs, and command behavior.

Good findings cite:

- file path;
- line number;
- exact function / type / CLI surface / API / schema;
- observed behavior;
- expected contract.

Current source code wins over stale prose.

### 1.4 Scope Fences Are Product Quality

Every PR should state hard non-goals. Typical fences:

- no schema / migration / database growth unless explicitly scoped;
- no consensus or protocol change unless explicitly scoped;
- no public API / RPC surface change unless explicitly scoped;
- no credential, key, signing, or fund-moving behavior unless explicitly scoped;
- no generated artifacts unless a release-packaging phase says so;
- no broad modernization hidden inside a targeted PR;
- no private strategy, topology, economics, secrets, or internal archives in
  public outputs.

Scope fences should be backed by tests, grep checks, or review checklists when
practical.

## 2. Risk Classes

Use risk classes to decide review depth.

| Class | Examples | Required review |
| --- | --- | --- |
| A | consensus, wallet funds, signing, schema migration, public API, mining selection, startup lifecycle, irreversible data mutation, security-sensitive config | Multi-reviewer gate recommended |
| B | config flags, read-only CLI, observability, bounded runtime behavior, operator docs | One primary reviewer; escalate if P1/P2 disagreement appears |
| C | docs index, comments, typo fixes, test-only cleanup, process docs | One reviewer or documented self-review |

Class can be raised by reviewer judgment. Class should rarely be lowered after
P1/P2 findings appear.

## 3. Roles

The same human or model may perform multiple roles, but artifacts must stay
separate.

| Role | Responsibility |
| --- | --- |
| Lead / phase author | Drafts preflight and implementation prompt, resolves findings, owns final tradeoffs |
| Architect reviewer | Verifies source facts, reviews design, issues P1/P2/P3/Watch findings |
| Secondary reviewer | Independently reviews high-risk or disputed decisions |
| Code agent | Implements only from accepted binding prompt |
| Implementation reviewer | Reviews working tree against binding prompt and preflight |
| Integrator | Commits, merges, runs post-merge validation, updates process docs |

Do not optimize for a fixed model assignment. Select agents by task risk,
available context, cost, latency, and validation strength.

## 4. Stage 1: Preflight Architecture

Preflight answers:

> What should be built, and what must not be built?

Typical filename:

```text
docs/<pr-or-phase>-<topic>-preflight-r1.md
```

Required content:

- objective;
- source-fact baseline;
- proposed scope;
- hard non-goals;
- data / schema / persistence impact;
- CLI / API / output / exit-code contract;
- validation and mutation rules;
- public/private boundary if relevant;
- integrity fences;
- test floor;
- open questions;
- explicit gate target.

Preflight review should:

- verify source facts line by line;
- challenge scope creep;
- identify contradictions;
- classify findings as P1, P2, P3, or Watch;
- decide whether the work may proceed to implementation prompt.

Severity taxonomy:

| Severity | Meaning | Gate effect |
| --- | --- | --- |
| P1 | Wrong, unsafe, contradictory, or not implementable | Blocks next stage |
| P2 | Ambiguous enough to cause implementation churn or quality risk | Blocks unless explicitly moved into prompt |
| P3 | Precision or polish | May fold forward |
| Watch | Future or non-blocking concern | Does not block |

## 5. Stage 2: Implementation Prompt / Plan

The implementation prompt answers:

> Exactly what should the code agent do?

Typical filename:

```text
docs/<pr-or-phase>-<topic>-implementation-prompt-r1.md
```

Required content:

- binding preflight revision;
- binding review findings;
- objective;
- hard non-goals;
- file ownership;
- do-not-modify list;
- behavior and output contracts;
- validation order;
- fixtures and test seams;
- test floor;
- integrity fences;
- docs updates;
- validation gates;
- required implementation report format.

Prompt review should verify:

- faithful translation of accepted preflight;
- no contradictions;
- executable test floor;
- exact enough output and error contracts;
- narrow file ownership;
- deterministic fixture / seam mechanisms;
- stale tests named;
- no impossible validation gate.

Implementation starts only when the implementation prompt is accepted.

## 6. Stage 3: Implementation

The code agent implements from the accepted prompt, not from memory or from a
planning note.

Rules:

- read relevant code before editing;
- keep edits inside declared ownership;
- follow local patterns;
- avoid unrelated cleanup;
- do not modify generated artifacts unless scoped;
- run validation gates before reporting;
- report skipped gates explicitly.

Implementation report should include:

- changed files;
- behavior summary;
- test mapping to prompt floor;
- scope-fence proof;
- validation outputs;
- dependency changes;
- generated artifact status;
- skipped validations.

## 7. Stage 4: Implementation Review

Implementation review consumes the working tree, not only committed changes.

Reviewer checklist:

- binding prompt and preflight named;
- changed files match ownership;
- review findings discharged;
- behavior matches contracts;
- hard non-goals preserved;
- test floor covered;
- validation gates actually run;
- generated artifacts understood;
- worktree state understood.

Implementation review output should include:

- verdict;
- validation gate table;
- item-by-item compliance;
- P1/P2/P3 findings;
- watch items;
- merge-readiness decision;
- no-modification confirmation if no edits were made by reviewer.

Merge only when P1 and blocking P2 findings are zero.

## 8. Stage 5: Merge And Post-Merge Validation

After implementation review accepts:

1. commit scoped changes;
2. push the feature branch;
3. merge into the integration baseline;
4. run post-merge validation;
5. update progress docs and indexes;
6. record any skipped validation.

Use project-local commands from the project's `AGENTS.md`, `CLAUDE.md`,
`Process.md`, or accepted prompt.

## 9. Multi-Reviewer Gate

High-risk Class A work should use multiple independent reviewers. See
`multi-reviewer-gate-r1.md`.

Default rule:

- one primary reviewer for ordinary work;
- two to three reviewers for high-risk or disputed decisions;
- independent review first, then lead aggregation;
- no implementation until P1/P2 resolution is documented.

## 10. Worktree Hygiene

Follow `worktree-hygiene-r1.md`.

At minimum:

- inspect `git status --short --branch` before and after;
- do not overwrite unrelated dirty changes;
- use independent branches or `git worktree` for parallel agents;
- review-only agents should not edit files;
- code agents should not modify preflight/review docs unless scoped;
- never run destructive commands without explicit approval.

## 11. Project-Local Overrides

Each project may define local overrides in:

```text
AGENTS.md
CLAUDE.md
Process.md
docs/WORKFLOW.md
```

Local overrides should specify:

- canonical workflow version / commit;
- validation commands;
- branch names;
- public/private boundary;
- forbidden paths;
- generated artifacts;
- domain-specific risk rules.

If local overrides conflict with the canonical workflow, the accepted PR prompt
must state which rule controls and why.
