# Multi-Reviewer Gate R1

Date: 2026-05-07

This document defines when and how to use multiple independent reviewers.

## Purpose

Multi-reviewer gates reduce the chance that one model or reviewer misses a
structural issue in high-risk work. They are not required for every small task.

## When To Use

Use a multi-reviewer gate for Class A work:

- consensus or protocol changes;
- wallet funds, signing, key handling, or irreversible wallet mutation;
- database schema migration;
- public API / RPC surface;
- mining selection, reward, collateral, or payout behavior;
- daemon startup lifecycle;
- security-sensitive configuration;
- operator deployment guidance with real operational consequences;
- any design where reviewers already disagree on P1/P2 facts.

Class B work may escalate to multi-reviewer if:

- a P1/P2 finding is disputed;
- implementation risk is higher than expected;
- source facts are unstable or poorly understood;
- the change touches multiple ownership boundaries.

## Independence Rule

Reviewers should review independently before reading each other's findings.

The lead should provide the same review packet to each reviewer:

- objective;
- binding docs;
- source baseline;
- branch and worktree state;
- explicit questions;
- expected output format.

Do not ask reviewer 2 to "check reviewer 1's answer" for the first pass. That
turns an independent review into a confirmation exercise.

## Aggregation

The lead creates a resolution ledger:

```text
| ID | Reviewer | Severity | Finding | Decision | Resolution | Artifact |
| --- | --- | --- | --- | --- | --- | --- |
```

Decision values:

- accepted;
- accepted with modification;
- rejected with reason;
- deferred to prompt;
- deferred to future PR;
- needs human decision.

Any P1 from any reviewer blocks the next stage until resolved or explicitly
overridden by the human owner with source-fact evidence.

P2 findings block by default. The lead may move a P2 into the implementation
prompt if it is prompt-actionable and not structurally blocking.

## Disagreement Policy

When reviewers disagree:

1. verify source facts locally;
2. identify whether disagreement is factual, risk tolerance, or wording;
3. record both positions;
4. decide explicitly;
5. update the preflight or prompt with the chosen contract.

Do not hide disagreement by summarizing only the winning view.

## Reviewer Output Format

Each reviewer should return:

- verdict;
- source-fact verification;
- P1 findings;
- P2 findings;
- P3 findings;
- Watch items;
- gate recommendation;
- no-modification confirmation if review-only.

## Cost Control

Use multi-reviewer gates only where risk justifies it. For low-risk docs or
mechanical changes, one reviewer or documented self-review is enough.

Do not encode specific model pricing into the workflow. Model prices and
capabilities change. Select reviewers by risk, context length, speed, cost, and
available validation.
