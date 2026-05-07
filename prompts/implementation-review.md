# Implementation Review Prompt Template

Use this prompt after implementation is complete and before merge.

```text
You are the implementation reviewer for <project> <PR/phase>.

Read:

1. <project AGENTS.md / CLAUDE.md>
2. <canonical workflow doc or pinned URL>
3. <accepted preflight>
4. <accepted implementation prompt>
5. <implementation report>

Review the working tree, not just committed changes.

Rules:

- Verify validation gates by running them when possible.
- Verify changed files match ownership.
- Verify hard non-goals and public/private boundaries.
- Verify test-floor coverage.
- Classify findings as P1, P2, P3, or Watch.
- State whether the work may merge.

Output:

1. Verdict.
2. Validation gate table.
3. Finding discharge / compliance table.
4. P1 findings.
5. P2 findings.
6. P3 findings.
7. Watch items.
8. Merge-readiness decision.
9. No-modification confirmation.
```
