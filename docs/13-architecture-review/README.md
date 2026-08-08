# 13 — Architecture review

Purpose: evaluate whether the architecture satisfies the prioritised quality
attribute scenarios, and surface risks, sensitivity points and trade-off points
before they become expensive.

The evaluation follows an ATAM-style structure.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Architecture evaluation report | [`architecture-review-template.md`](architecture-review-template.md) | Not started |
| Risk register | [`risk-register-template.md`](risk-register-template.md) | Not started |
| Review checklist | [`review-checklist.md`](review-checklist.md) | Ready |

## Inputs

Utility tree and scenarios ([`../04-quality-attributes`](../04-quality-attributes)),
architecture and views ([`../07-architecture`](../07-architecture),
[`../09-c4`](../09-c4)), ADR log ([`../08-adr`](../08-adr)), constraints
([`../05-constraints`](../05-constraints)), security review
([`../12-security`](../12-security)).

## Exit criteria

- Each (H, H) scenario analysed with an explicit verdict.
- Risks recorded with owners; risk themes summarised for stakeholders.
- Any decision changed as a result of the review is captured in a new ADR.
