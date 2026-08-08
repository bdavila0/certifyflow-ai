# Dynamic view — <scenario name>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Level | Container \| Component |
| Realises | FR-x / QA-x |

## Scenario

What happens, when it is triggered and what the outcome is.

## Sequence

```mermaid
sequenceDiagram
  actor U as <Actor>
  participant A as <Container A>
  participant B as <Container B>
  U->>A: <step 1>
  A->>B: <step 2>
  B-->>A: <step 3>
  A-->>U: <result>
```

## Step notes

| Step | Description | Failure mode | Handling |
| ---- | ----------- | ------------ | -------- |
| 1 | | | |

## Non-functional considerations

Latency budget, idempotency, ordering, retry and timeout expectations —
referenced to QA-x / NFR-x.

## Open questions

- TBD
