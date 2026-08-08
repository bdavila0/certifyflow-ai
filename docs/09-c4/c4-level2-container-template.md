# C4 level 2 — Containers

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Parent | C4 level 1 — System context |

Containers are separately runnable or deployable units. Technology labels stay
`TBD` until the corresponding ADR is accepted.

## Diagram

```mermaid
flowchart TB
  subgraph CF["CertifyFlow [Software system]"]
    web["Web application<br/>[Container: TBD]<br/>Administration and participant UI"]
    api["Application API<br/>[Container: TBD]<br/>Business capabilities"]
    cert["Certificate service<br/>[Container: TBD]<br/>Issues and verifies certificates"]
    store["Primary data store<br/>[Container: TBD]<br/>Courses, events, participants, attendance"]
    docs["Certificate store<br/>[Container: TBD]<br/>Generated certificate artifacts"]
  end

  admin["Course administrator [Person]"] --> web
  verifier["Verifier [Person]"] --> api
  web --> api
  api --> store
  api --> cert
  cert --> docs
```

The containers above are illustrative placeholders to show the expected shape;
replace them with the decomposition actually agreed and back each one with an
ADR.

## Element catalogue

| Container | Responsibility | Technology | Decided in |
| --------- | -------------- | ---------- | ---------- |
| | | TBD | ADR-x |

## Relationships

| From | To | Purpose | Interaction style | Data exchanged |
| ---- | -- | ------- | ----------------- | -------------- |
| | | | synchronous / asynchronous | |

## Quality attribute notes

| Scenario | How this decomposition responds |
| -------- | ------------------------------- |
| QA-x | |

## Open questions

- TBD
