# Requirements analysis — <iteration>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |

Turns raw findings from elicitation into classified, deduplicated, prioritised
requirements.

## Classification of findings

| Finding | Classified as | Resulting ID | Rationale |
| ------- | ------------- | ------------ | --------- |
| F-1 | Functional / Non-functional / Constraint / Assumption / Out of scope | FR-1 | |

## Conflicts

| ID | Conflicting items | Nature of conflict | Resolution | Decided in |
| -- | ----------------- | ------------------ | ---------- | ---------- |
| C-1 | FR-x vs NFR-y | | | TRD-x / ADR-x |

## Duplicates and merges

| Kept | Merged in | Note |
| ---- | --------- | ---- |
| | | |

## Gaps

| Gap | Impact | Action |
| --- | ------ | ------ |
| | | |

## Prioritisation

| ID | MoSCoW | Business value | Effort (T-shirt) | Risk | Rationale |
| -- | ------ | -------------- | ---------------- | ---- | --------- |
| FR-1 | Must | | | | |

## Domain model (conceptual, not a design)

```mermaid
classDiagram
  class Course
  class TrainingEvent
  class Participant
  class Enrolment
  class AttendanceRecord
  class Certificate
  Course "1" --> "*" TrainingEvent
  TrainingEvent "1" --> "*" Enrolment
  Participant "1" --> "*" Enrolment
  Enrolment "1" --> "*" AttendanceRecord
  Enrolment "1" --> "0..1" Certificate
```

Adjust to the agreed glossary. Concepts only — no persistence or technology.

## Open questions

- TBD
