# 06 — Trade-off analysis

Purpose: compare viable options against the prioritised quality attributes and
constraints, and make the reasoning explicit before a decision is taken.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Trade-off analysis | [`trade-off-analysis-template.md`](trade-off-analysis-template.md) | Not started |

## Rules

- At least two genuine options, plus the "do nothing / defer" option.
- Options are evaluated against `QA-*` scenarios and `CON-*` constraints, not
  against opinions.
- A trade-off analysis does not decide; it recommends. The decision is recorded
  as an `ADR-*`.
- Sensitivity points (where a small change flips the recommendation) and
  trade-off points (where attributes conflict) are named explicitly.

## Exit criteria

- Every architecturally significant decision has a `TRD-*` before its ADR, or
  the ADR explains why no alternatives existed.

## Outputs consumed by

[`../08-adr`](../08-adr) and [`../13-architecture-review`](../13-architecture-review).
