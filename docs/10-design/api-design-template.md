# Interface design — <interface name>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Provider | <component> |
| Consumers | |
| Implements | FR-x |
| Style decided in | ADR-x (`TBD` until accepted) |

The interaction style (request/response, messaging, batch) and its
technology are decided by ADR. Until then, specify the contract semantically.

## Operations

### <operation name>

| Field | Value |
| ----- | ----- |
| Purpose | |
| Actor / caller | |
| Authorisation | which role or permission is required |
| Idempotent | yes / no |
| Expected frequency | |

**Request**

| Field | Type | Required | Rules |
| ----- | ---- | -------- | ----- |
| | | | |

**Response**

| Field | Type | Notes |
| ----- | ---- | ----- |
| | | |

**Errors**

| Condition | Meaning | Caller action |
| --------- | ------- | ------------- |
| | | |

**Preconditions / postconditions**

- 

**Example (illustrative, format TBD)**

```
request:  <operation> { ... }
response: { ... }
```

## Versioning and compatibility

Rules for evolving this contract without breaking consumers.

## Non-functional expectations

Reference NFR-x / QA-x for latency, throughput, availability and rate limits.

## Open questions

- TBD
