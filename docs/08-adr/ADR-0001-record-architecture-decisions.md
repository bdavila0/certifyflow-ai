# ADR-0001 — Record architecture decisions

| Field | Value |
| ----- | ----- |
| Status | Accepted |
| Date | 2026-08-08 |
| Deciders | CertifyFlow engineering team |
| Consulted | — |
| Informed | All contributors |
| Related | [`../../AGENTS.md`](../../AGENTS.md) |

## Context

CertifyFlow is being specified before any implementation. Decisions taken
during requirements, architecture and design work will otherwise be scattered
across documents and chat, making them impossible to audit or reopen. The
project also involves AI agents contributing documentation, which increases the
risk of decisions appearing without a traceable rationale.

## Decision

We will record every architecturally significant decision as an Architecture
Decision Record in `docs/08-adr`, using
[`adr-template.md`](adr-template.md) and the numbering scheme
`ADR-NNNN-short-title.md`.

A decision is architecturally significant when it is expensive to reverse,
constrains the structure of the system, affects a prioritised quality
attribute, or commits the project to an external dependency or technology.

Accepted ADRs are immutable except for their status field; changes are made by
writing a new ADR that supersedes the old one.

## Alternatives considered

| Option | Summary | Why not chosen |
| ------ | ------- | -------------- |
| Decisions inside the architecture document | Keep rationale in one large document | Rationale is lost when the document is rewritten; no history of superseded decisions |
| Decisions in issue tracker only | Track decisions as tickets | Not versioned with the documentation; hard to read as a set |

## Consequences

**Positive**
- Decisions and their rationale are versioned alongside the documentation.
- Superseded decisions remain readable, so reasoning can be reopened fairly.
- Contributors, human or AI, have a single place to check what is already
  settled.

**Negative / accepted costs**
- Writing an ADR adds effort to each decision.
- Judging significance requires care; when in doubt, write the ADR.

**Neutral**
- The ADR log becomes the entry point for architecture onboarding.

## Compliance

Pull request review checks that any decision introduced by a change has a
corresponding ADR, as required by the definition of done in `AGENTS.md`.

## Follow-up actions

| Action | Owner | Due |
| ------ | ----- | --- |
| Keep the ADR log table in `README.md` up to date with each new ADR | Author of the ADR | On merge |

## Notes

This ADR follows the format popularised by Michael Nygard, extended with
compliance and follow-up sections.
