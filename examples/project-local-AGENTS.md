# AGENTS.md Example

This project adopts Review-Gated Development Workflow R2.

Canonical workflow:

```text
../review-gated-agent-workflow/docs/review-gated-development-workflow-r2.md
```

Local overrides:

- read this file before work;
- use project-specific validation commands below;
- do not commit generated artifacts;
- use project-specific public/private rules.

Agents may read private context from `<private-doc-path>` if permitted by the
project owner. Public outputs must be rewritten as public-safe summaries and
must not cite private archives directly.

Required stages:

1. preflight;
2. architecture review;
3. implementation prompt;
4. implementation prompt review;
5. implementation;
6. implementation review;
7. merge and post-merge validation.

Validation:

```bash
<project validation commands>
```
