# C4 level 1 — System context

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Scope | CertifyFlow as a whole |

## Diagram

```mermaid
flowchart TB
  admin["Course administrator<br/>[Person]<br/>Manages courses and events"]
  participant_p["Participant<br/>[Person]<br/>Attends events, receives certificates"]
  verifier["Certificate verifier<br/>[Person or organisation]<br/>Checks certificate authenticity"]

  cf["CertifyFlow<br/>[Software system]<br/>Manages courses, events, participants,<br/>attendance and digital certificates"]

  ext1["External system<br/>[Software system]<br/>TBD - see ADR-x"]

  admin --> cf
  participant_p --> cf
  verifier --> cf
  cf --> ext1
```

## Element catalogue

| Element | Type | Responsibility / interest |
| ------- | ---- | ------------------------- |
| Course administrator | Person | |
| Participant | Person | |
| Instructor | Person | |
| Certificate verifier | Person / organisation | |
| CertifyFlow | Software system | |
| <external system> | Software system | |

## Relationships

| From | To | Purpose | Interaction style |
| ---- | -- | ------- | ----------------- |
| | | | |

## Assumptions and open questions

- External systems are `TBD` until an ADR selects them.
- TBD
