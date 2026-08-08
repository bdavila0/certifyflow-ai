# C4 level 3 — Components of <container>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Parent container | <container name> |

## Diagram

```mermaid
flowchart TB
  subgraph C["<container> [Container: TBD]"]
    c1["<Component A><br/>[Component]<br/>responsibility"]
    c2["<Component B><br/>[Component]<br/>responsibility"]
    c3["<Component C><br/>[Component]<br/>responsibility"]
    c1 --> c2
    c2 --> c3
  end
  ext["<other container>"] --> c1
```

## Component catalogue

| Component | Responsibility | Depends on | Interfaces provided | Requirements covered |
| --------- | -------------- | ---------- | ------------------- | -------------------- |
| | | | | FR-x |

## Design principles applied

Which rules keep this container coherent (for example dependency direction,
boundary of the domain logic), each linked to its ADR.

## Open questions

- TBD
