# 08 — Architecture Decision Records

Every decision that is costly to reverse, constrains the solution, or would
otherwise be re-litigated later is recorded here.

## Rules

- One decision per ADR, numbered sequentially and never renumbered:
  `ADR-NNNN-short-title.md`.
- Status lifecycle: `Proposed` → `Accepted` → (`Deprecated` | `Superseded by ADR-NNNN`).
- An accepted ADR is never edited except to change its status; write a new ADR
  instead.
- The ADR states the decision and its consequences; the comparison of options
  lives in the corresponding `TRD-*`.
- **No architectural decision may be implied by other documents without an ADR.**

## Log

| ID | Title | Status | Date | Supersedes | Related |
| -- | ----- | ------ | ---- | ---------- | ------- |
| [ADR-0001](ADR-0001-record-architecture-decisions.md) | Record architecture decisions | Accepted | 2026-08-08 | — | — |

## Templates

- [`adr-template.md`](adr-template.md)
