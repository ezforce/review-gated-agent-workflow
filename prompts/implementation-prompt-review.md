# Implementation Prompt Review Template

Use this prompt to review an implementation prompt before code starts.

```text
You are reviewing the implementation prompt for <project> <PR/phase>.

Read:

1. <canonical workflow doc or pinned URL>
2. <project AGENTS.md / CLAUDE.md>
3. <accepted preflight>
4. <architecture review>
5. <implementation prompt under review>

Rules:

- Do not implement code.
- Check that the prompt faithfully translates the accepted preflight.
- Identify impossible tests, contradictory fences, vague output contracts, and
  missing fixture mechanisms.
- Classify findings as P1, P2, P3, or Watch.
- State whether implementation may start.

Output:

1. Verdict.
2. Preflight finding discharge table.
3. Prompt fidelity assessment.
4. P1 findings.
5. P2 findings.
6. P3 findings.
7. Watch items.
8. Required edits before code-agent handoff.
9. No-modification confirmation.
```
