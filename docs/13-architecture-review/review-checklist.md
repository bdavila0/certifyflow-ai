# Architecture review checklist

Use before and during an evaluation session. Each item is answered
yes / no / partial with evidence.

## Drivers and traceability

- [ ] Business goals are stated with measurable success indicators.
- [ ] Stakeholders and their concerns are recorded and addressed somewhere.
- [ ] Every `Must` requirement traces to an architectural element.
- [ ] Prioritised quality attribute scenarios exist and are ranked.
- [ ] Constraints are recorded with their source of authority.

## Decisions

- [ ] Every significant decision has an ADR with status and consequences.
- [ ] Alternatives were compared in a trade-off analysis, or absence explained.
- [ ] No technology appears in the documentation without an accepted ADR.
- [ ] Superseded decisions are marked, not deleted.

## Structure

- [ ] Context, container and component views exist and are consistent.
- [ ] Every element has a single, stated responsibility.
- [ ] Interfaces are specified by contract, including errors.
- [ ] Cross-cutting concerns have a named approach.
- [ ] Runtime scenarios cover issuance and verification end to end.

## Quality attributes

- [ ] Each (H, H) scenario has an explicit architectural response.
- [ ] Response measures are quantified or explicitly `TBD` with an owner.
- [ ] Sensitivity and trade-off points are identified.
- [ ] Failure modes and degraded operation are described.

## Data and security

- [ ] Data ownership, lifecycle and retention are defined per entity.
- [ ] Personal data is identified and its handling constrained.
- [ ] Threat model covers all trust boundaries.
- [ ] Certificate authenticity, tamper evidence and revocation are specified.
- [ ] Audit trail requirements are defined.

## Operability and evolution

- [ ] Observability signals are defined for key flows.
- [ ] Deployment environments and their differences are described.
- [ ] Expected changes are identified and the architecture accommodates them.
- [ ] Testability of each significant element is addressed.

## Documentation hygiene

- [ ] Every document follows its template and has a status and owner.
- [ ] Open questions are listed with owners rather than left implicit.
- [ ] Phase indexes link to all artifacts in the folder.
