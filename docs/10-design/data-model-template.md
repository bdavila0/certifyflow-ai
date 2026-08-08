# Data model

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Level | Conceptual \| Logical |

Storage technology is not chosen here; describe entities, relationships and
rules. Physical modelling waits for the corresponding ADR.

## Entity relationship view

```mermaid
erDiagram
  COURSE ||--o{ TRAINING_EVENT : schedules
  TRAINING_EVENT ||--o{ SESSION : contains
  PARTICIPANT ||--o{ ENROLMENT : holds
  TRAINING_EVENT ||--o{ ENROLMENT : receives
  ENROLMENT ||--o{ ATTENDANCE_RECORD : produces
  ENROLMENT ||--o| CERTIFICATE : results_in
  CERTIFICATE_TEMPLATE ||--o{ CERTIFICATE : formats
```

Adjust to the agreed glossary.

## Entity catalogue

### <Entity>

| Field | Value |
| ----- | ----- |
| Definition | |
| Owner (component) | |
| Identity | natural / surrogate; uniqueness rule |
| Lifecycle | created / updated / archived / deleted by |
| Retention | |
| Personal data | yes / no; category |

| Attribute | Type (logical) | Required | Rules | Personal data |
| --------- | -------------- | -------- | ----- | ------------- |
| | | | | |

## Relationships

| From | To | Cardinality | Rule on delete |
| ---- | -- | ----------- | -------------- |
| | | | |

## Invariants and business rules

| ID | Rule | Enforced by |
| -- | ---- | ----------- |
| BR-1 | | |

## Data classification and protection

| Entity / attribute | Classification | Handling requirement | Source |
| ------------------ | -------------- | -------------------- | ------ |
| | Public / Internal / Confidential / Personal | | CON-x |

## Auditing

Which changes are audited, what an audit record contains, and how long it is
kept.

## Open questions

- TBD
