# Worktree Hygiene R1

Date: 2026-05-07

This document defines branch, worktree, and dirty-state rules for agentic
development.

## Why This Exists

AI agents can accidentally overwrite unrelated work, commit generated artifacts,
or mix multiple tasks in one dirty tree. Worktree hygiene prevents hidden
coupling and makes reviews reproducible.

## Baseline Checks

Before work:

```bash
git status --short --branch
git branch --show-current
git log --oneline -5
```

After work:

```bash
git status --short --branch
git diff --stat
git diff --check
```

Implementation reports should include worktree state and any untracked files.

## Branching

Use one branch per PR or phase.

Preferred names:

```text
<project>/pr<N>-<topic>
<phase>-<topic>-preflight
<phase>-<topic>
```

Avoid doing unrelated work on integration branches unless it is a small docs
or process update intentionally scoped to that branch.

## Parallel Agents

For parallel implementation, use one of:

- independent `git worktree` per agent; or
- strict non-overlapping write sets in the same tree.

Each agent must be told:

- owned files / directories;
- forbidden files / directories;
- whether it may commit;
- whether it may edit docs;
- validation it owns.

Review-only agents should not edit files.

## Dirty Worktree Rule

If an agent sees existing dirty changes:

1. assume they belong to the user or another agent;
2. do not revert them;
3. do not overwrite them;
4. determine whether they affect the current task;
5. ask for direction only if they block the task.

Unrelated dirty files should be ignored and left untouched.

## Generated Artifacts

Generated files must not be committed unless the accepted prompt says so.

Common examples:

- `dist/`;
- binaries;
- logs;
- appdata;
- wallet databases;
- local credential files;
- `.DS_Store`;
- editor state.

If generated artifacts already exist, mention them in the report and leave them
alone.

## Destructive Commands

Do not run destructive commands without explicit approval:

```text
git reset --hard
git checkout -- .
git clean -fd
rm -rf
```

If cleanup is required, state exactly what will be removed and why.

## Commit Discipline

Commits should be:

- narrow;
- branch-scoped;
- free of generated artifacts;
- free of unrelated user changes;
- named by purpose, not by tool.

Before commit:

```bash
git diff --cached --check
git diff --cached --stat
```

After commit:

```bash
git status --short --branch
git log --oneline -3
```

## Review Packet Worktree Fields

Review packets should include:

- branch name;
- base commit;
- current HEAD;
- dirty-state summary;
- untracked files;
- generated artifacts;
- whether reviewer may edit files.
