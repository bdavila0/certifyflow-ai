# Threat model — <scope>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Based on | C4 level 2 / level 3 views |
| Method | STRIDE |

## 1. What are we building?

Scope of the model, the views it is based on, and what is excluded.

## 2. Assets

| Asset | Classification | Why it is valuable | Owner |
| ----- | -------------- | ------------------ | ----- |
| Participant personal data | Personal | | |
| Attendance records | Confidential | | |
| Issued certificates | Confidential / public-verifiable | | |
| Signing material / trust anchor | Secret | | |
| Audit trail | Confidential | | |

## 3. Trust boundaries and data flows

```mermaid
flowchart LR
  subgraph Untrusted
    U[User / verifier]
  end
  subgraph Trusted["CertifyFlow trust boundary"]
    A[Container A]
    B[Container B]
  end
  U -->|flow 1| A
  A -->|flow 2| B
```

| Flow | From | To | Crosses boundary | Data |
| ---- | ---- | -- | ---------------- | ---- |
| 1 | | | yes / no | |

## 4. What can go wrong? (STRIDE per flow / element)

| ID | Element or flow | Category | Threat | Existing control | Likelihood | Impact | Risk |
| -- | --------------- | -------- | ------ | ---------------- | ---------- | ------ | ---- |
| T-1 | | Spoofing | | | | | |
| T-2 | | Tampering | | | | | |
| T-3 | | Repudiation | | | | | |
| T-4 | | Information disclosure | | | | | |
| T-5 | | Denial of service | | | | | |
| T-6 | | Elevation of privilege | | | | | |

Domain-specific threats to consider: forged certificates, replay of a
verification response, unauthorised bulk export of participants, backdating of
attendance, tampering with certificate templates, leakage through public
verification links, insider issuance without approval.

## 5. What are we going to do about it?

| Threat | Mitigation | Type | Owner | Tracked as | Verified by |
| ------ | ---------- | ---- | ----- | ---------- | ----------- |
| T-1 | | Preventive / detective / corrective | | NFR-x / ADR-x | TC-x |

## 6. Accepted risks

| Threat | Rationale | Accepted by | Review date |
| ------ | --------- | ----------- | ----------- |
| | | | |

## 7. Open questions

- TBD
