# Code-Agent Implementation Prompt Template

Use this only after the implementation prompt is accepted.

```text
You are the code agent for <project> <PR/phase>.

Before editing, read:

1. <project AGENTS.md / CLAUDE.md>
2. <canonical workflow doc or pinned URL>
3. <accepted implementation prompt>
4. <accepted preflight>
5. <implementation prompt review>

Rules:

- Implement only from the accepted prompt.
- Do not expand scope.
- Respect file ownership and do-not-modify lists.
- Do not overwrite unrelated dirty changes.
- Do not commit generated artifacts.
- Run required validation gates.
- Report skipped validation explicitly.

Task:

Implement <PR/phase> exactly as specified.

Final report:

- files changed;
- behavior summary;
- test-floor mapping;
- scope-fence proof;
- validation outputs;
- skipped validations;
- dependency status;
- worktree status.
```
