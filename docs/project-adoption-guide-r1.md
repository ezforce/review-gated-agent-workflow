# Project Adoption Guide R1

Date: 2026-05-07

This guide explains how a project should adopt the canonical review-gated
workflow without copying the whole workflow into every repository.

## Recommended Local Files

Add or update:

```text
AGENTS.md
CLAUDE.md
Process.md
docs/WORKFLOW.md
```

`AGENTS.md` and `CLAUDE.md` should tell agents what to read first and what
project-specific constraints override the generic workflow.

`Process.md` should record current branch state, integrated PRs/phases, future
work, and validation posture.

`docs/WORKFLOW.md` should point to the canonical workflow version and summarize
local overrides.

## Pin The Canonical Version

Do not rely only on a floating `main` branch.

Record:

```text
Canonical workflow: review-gated-development-workflow-r2
Source: <repo-or-url>
Pinned commit: <commit hash or local snapshot date>
Local overrides: AGENTS.md, CLAUDE.md, Process.md
```

For private-only projects, a local filesystem path is acceptable. For public
projects, prefer a public URL or vendored public-safe snapshot.

## Local Override Template

Each project should define:

- repository mission;
- sibling repositories;
- public/private boundary;
- current branch model;
- current integrated baseline;
- validation commands;
- forbidden files;
- generated artifacts;
- high-risk surfaces;
- PR naming convention;
- agent permissions.

## Public / Private Repositories

If private docs are allowed as context, say so explicitly:

```text
Agents may read ../private-repo/docs for context.
Public outputs must not cite, copy, or leak private archive text, topology,
strategy, economics, private addresses, hostnames, secrets, or operational
assumptions.
Public docs must be rewritten as public-safe summaries.
```

## First Adoption Commit

Suggested commit:

```text
docs: adopt review-gated agent workflow
```

Include:

- `AGENTS.md`;
- `CLAUDE.md`;
- `docs/WORKFLOW.md`;
- README / docs index links.

Do not mix workflow adoption with product code changes.

## Pilot Recommendation

Use one real but bounded PR as the first pilot. Observe:

- whether reviewers had enough context;
- whether the multi-reviewer gate was too heavy or too light;
- whether the test floor was executable;
- whether worktree hygiene prevented conflicts;
- whether implementation agents understood the prompt;
- whether final reports were reviewable.

Record process findings as a workflow R2.1 / R3 update rather than silently
changing project habits.
