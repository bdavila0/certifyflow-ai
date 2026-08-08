# 07 — Architecture design

Purpose: describe the structure of the system, the significant elements, their
responsibilities and relationships, and how the architecture satisfies the
prioritised quality attributes.

No technology is selected here. Elements are described by responsibility and
interaction style; any technology choice must first pass through
[`../06-trade-offs`](../06-trade-offs) and be recorded in [`../08-adr`](../08-adr).

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Architecture overview | [`architecture-overview-template.md`](architecture-overview-template.md) | Not started |
| Architecture view | [`architecture-view-template.md`](architecture-view-template.md) | Not started |

## Views to produce

| View | Question it answers | Where |
| ---- | ------------------- | ----- |
| Context | Who uses the system and what it depends on | [`../09-c4`](../09-c4) |
| Container | What the deployable/runtime units are | [`../09-c4`](../09-c4) |
| Component | How each unit is structured internally | [`../09-c4`](../09-c4) |
| Information | What data exists, who owns it, how it flows | [`../10-design`](../10-design) |
| Deployment | Where things run, in which environments | this folder |
| Operational | How the system is monitored and operated | this folder |

## Exit criteria

- Every (H, H) quality attribute scenario has an explicit architectural
  response.
- Every significant element has a stated responsibility and its interfaces
  named.
- All decisions embedded in the description have ADRs.

## Outputs consumed by

[`../09-c4`](../09-c4), [`../10-design`](../10-design),
[`../12-security`](../12-security), [`../13-architecture-review`](../13-architecture-review).
