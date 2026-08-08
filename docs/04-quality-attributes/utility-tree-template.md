# Utility tree

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |

Prioritised decomposition of system utility into quality attributes, their
refinements and the scenarios that make them concrete.

Ranking is `(business importance, architectural difficulty)` with values H/M/L.

| Quality attribute | Refinement | Scenario | Rank |
| ----------------- | ---------- | -------- | ---- |
| Performance | Certificate generation latency | QA-1 | (H, M) |
| Availability | Verification endpoint uptime | QA-2 | (H, H) |
| Security | Certificate authenticity and tamper evidence | QA-3 | (H, H) |
| Modifiability | Add a new certificate template | QA-4 | (M, M) |
| Usability | Bulk attendance capture | QA-5 | (M, L) |
| Interoperability | Export/import of participant data | QA-6 | (M, M) |
| Observability | Trace of certificate lifecycle | QA-7 | (M, M) |

Rows above are placeholders showing the expected shape; replace them with the
scenarios actually agreed with stakeholders.

```mermaid
flowchart LR
  U[Utility] --> P[Performance]
  U --> A[Availability]
  U --> S[Security]
  U --> M[Modifiability]
  U --> USA[Usability]
  P --> QA1[QA-1]
  A --> QA2[QA-2]
  S --> QA3[QA-3]
  M --> QA4[QA-4]
  USA --> QA5[QA-5]
```

## Top-ranked scenarios driving architecture

| Scenario | Rank | Feeds |
| -------- | ---- | ----- |
| QA-x | (H, H) | TRD-x, ADR-x |

## Open questions

- TBD
