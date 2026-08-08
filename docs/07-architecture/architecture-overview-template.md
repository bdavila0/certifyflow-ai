# Architecture overview

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Related | QA-*, CON-*, ADR-* |

## 1. Purpose and audience

Who reads this document and what they should be able to do after reading it.

## 2. Architectural drivers

| Driver | Type | Source | Influence on the architecture |
| ------ | ---- | ------ | ----------------------------- |
| | Quality attribute / constraint / key functionality | QA-x / CON-x / FR-x | |

## 3. Architectural approach

The organising principles chosen (for example layering, separation of the
verification path from the issuance path, event-driven propagation), described
as responsibilities and interaction styles — not products.

Each principle links to the ADR that adopted it.

## 4. Significant elements

| Element | Responsibility | Provides | Consumes | Rationale |
| ------- | -------------- | -------- | -------- | --------- |
| | | | | |

## 5. Key interactions

```mermaid
sequenceDiagram
  actor A as <Actor>
  participant E1 as <Element>
  participant E2 as <Element>
  A->>E1: <request>
  E1->>E2: <collaboration>
  E2-->>E1: <result>
  E1-->>A: <response>
```

Describe at least: enrolment, attendance capture, certificate issuance, and
certificate verification by a third party.

## 6. Cross-cutting concerns

| Concern | Approach | Decided in |
| ------- | -------- | ---------- |
| Identity and access | | ADR-x |
| Auditability | | |
| Data retention | | |
| Error handling | | |
| Observability | | |
| Internationalisation | | |

## 7. How quality attributes are satisfied

| Scenario | Architectural response | Residual risk |
| -------- | ---------------------- | ------------- |
| QA-x | | |

## 8. Deployment and environments

Environments, their purpose and their differences, described abstractly.

## 9. Rejected approaches

| Approach | Why rejected | Reference |
| -------- | ------------ | --------- |
| | | TRD-x |

## 10. Open questions

- TBD
