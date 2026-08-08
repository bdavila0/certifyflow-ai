# Detailed design — <component>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Implements | FR-x, NFR-x |
| Part of | <container> (C4 level 2) |
| Decisions | ADR-x |

## Responsibility

One paragraph: what this component is accountable for, and explicitly what it
is not.

## Provided interfaces

| Interface | Purpose | Consumers |
| --------- | ------- | --------- |
| | | |

Contracts are specified in [`api-design-template.md`](api-design-template.md).

## Required interfaces

| Dependency | Purpose | Failure impact |
| ---------- | ------- | -------------- |
| | | |

## Behaviour

### <operation name>

- **Inputs** …
- **Preconditions / invariants** …
- **Algorithm** step by step, in prose or pseudocode.
- **Outputs** …
- **Postconditions** …
- **Idempotency** …

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Issued
  Issued --> Revoked
  Issued --> Expired
  Revoked --> [*]
  Expired --> [*]
```

Replace with the state machine relevant to this component.

## Data owned

| Entity | Ownership | Lifecycle | Retention |
| ------ | --------- | --------- | --------- |
| | | | |

## Error handling

| Condition | Detection | Response | Caller-visible outcome |
| --------- | --------- | -------- | ---------------------- |
| | | | |

## Concurrency and consistency

Expected concurrent access, ordering guarantees, and consistency model.

## Observability

| Signal | Purpose | Notes |
| ------ | ------- | ----- |
| Log event | | |
| Metric | | |
| Audit record | | |

## Security considerations

Authorisation rules, sensitive data handled, and what is logged versus masked.
Cross-reference [`../12-security`](../12-security).

## Test hooks

How this component is made testable in isolation; related test cases TC-x.

## Open questions

- TBD
