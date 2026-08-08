# Deployment view — <environment>

| Field | Value |
| ----- | ----- |
| Status | Draft |
| Owner | <name / role> |
| Last updated | YYYY-MM-DD |
| Environment | Development \| Test \| Staging \| Production |

Infrastructure technologies remain `TBD` until an ADR selects them; describe
nodes by role.

## Diagram

```mermaid
flowchart TB
  subgraph Node1["<Node role><br/>[Deployment node: TBD]"]
    inst1["<Container instance>"]
  end
  subgraph Node2["<Node role><br/>[Deployment node: TBD]"]
    inst2["<Container instance>"]
  end
  inst1 --> inst2
```

## Node catalogue

| Node | Role | Hosts | Scaling | Notes |
| ---- | ---- | ----- | ------- | ----- |
| | | | | |

## Environment differences

| Aspect | Development | Test | Staging | Production |
| ------ | ----------- | ---- | ------- | ---------- |
| Data | | | | |
| Availability | | | | |
| Access | | | | |

## Open questions

- TBD
