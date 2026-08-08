# 10 — Detailed design

Purpose: refine the architecture into a design precise enough to implement,
while staying technology-neutral until the relevant ADRs are accepted.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Component detailed design | [`detailed-design-template.md`](detailed-design-template.md) | Not started |
| Data model | [`data-model-template.md`](data-model-template.md) | Not started |
| API / interface design | [`api-design-template.md`](api-design-template.md) | Not started |

## Rules

- Design elements trace back to `FR-*` / `NFR-*` and forward to `TC-*`.
- Interfaces are specified by contract (inputs, outputs, errors, invariants),
  not by framework-specific syntax.
- Any technology introduced here without an ADR is a defect in the design.

## Exit criteria

- Each significant component has a design covering behaviour, interfaces, data,
  error handling and observability.
- The data model defines ownership, lifecycle and retention for every entity.
- Certificate integrity and verification semantics are specified precisely.
