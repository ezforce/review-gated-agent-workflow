# Review-Gated Agent Workflow

This repository defines a project-agnostic workflow for AI-assisted software
development where design, implementation prompts, code changes, and reviews are
separate gated artifacts.

The workflow was extracted from successful `zent-public` and `zentwallet`
development, but it is intentionally generic. Projects should adopt it with
local overrides rather than copying and editing the whole workflow in every
repository.

## Start Here

- `docs/review-gated-development-workflow-r2.md` - canonical workflow.
- `docs/multi-reviewer-gate-r1.md` - when and how to use multiple reviewers.
- `docs/worktree-hygiene-r1.md` - branch, worktree, and dirty-state rules.
- `docs/project-adoption-guide-r1.md` - how to adopt the workflow in a project.
- `prompts/` - reusable prompt templates.
- `examples/` - example project-local instruction files.

## Core Idea

Do not let code start from vague intent.

Use this staged sequence:

1. preflight architecture;
2. architecture review;
3. implementation prompt / plan;
4. implementation prompt review;
5. implementation;
6. implementation review;
7. merge and post-merge validation.

Each stage has a concrete artifact and a gate decision. P1 findings block. P2
findings block unless explicitly accepted as prompt-actionable. P3 findings may
fold forward. Watch items are recorded future concerns.

## Project Adoption Model

Keep this repository as the canonical source. In each project, maintain only
short local files:

```text
AGENTS.md
CLAUDE.md
Process.md
docs/WORKFLOW.md
```

Those files should state:

- the canonical workflow version and pinned commit;
- project-local validation commands;
- project-local public/private rules;
- branch naming;
- forbidden paths and generated artifacts;
- risk-class overrides.

Do not rely only on a floating `main` URL for binding work. For each PR or
phase, record the workflow version or commit used by the gate.

## Public / Private Boundary

Projects may have private planning repositories and public code repositories.
Agents may read private docs if the project permits it, but public outputs must
be rewritten as public-safe summaries. Never copy private archive text,
hostnames, deployment topology, strategy, economics, private addresses,
credentials, or site-specific operational assumptions into public commits.

## PR-16 Pilot

`zent-public` PR-16 (`--nosvp` mining-only startup mode) is the first intended
pilot for the generalized workflow. The workflow should be observed and amended
as the PR moves through preflight, implementation prompt, implementation, and
implementation review.
