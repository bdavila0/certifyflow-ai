# 04 — Quality attributes

Purpose: express the quality requirements that shape the architecture as
concrete, testable scenarios, and rank them so trade-offs can be reasoned
about.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Quality attribute scenario | [`quality-attribute-scenario-template.md`](quality-attribute-scenario-template.md) | Not started |
| Utility tree | [`utility-tree-template.md`](utility-tree-template.md) | Not started |

## Rules

- A scenario uses the six-part form: source, stimulus, artifact, environment,
  response, response measure.
- Each scenario refines at least one `NFR-*` and is ranked for business
  importance and architectural difficulty (H/M/L).
- Scenarios ranked (H, H) drive the trade-off analysis and the architecture
  review.

## Exit criteria

- Every architecturally significant NFR has at least one scenario.
- The utility tree is prioritised and agreed with stakeholders.

## Outputs consumed by

[`../06-trade-offs`](../06-trade-offs), [`../07-architecture`](../07-architecture),
[`../11-testing`](../11-testing) and [`../13-architecture-review`](../13-architecture-review).
