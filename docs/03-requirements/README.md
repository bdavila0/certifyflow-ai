# 03 — Requirements

Covers lifecycle phases 3 to 6: elicitation, analysis, functional requirements
and non-functional requirements.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Elicitation plan and session notes | [`elicitation-plan-template.md`](elicitation-plan-template.md) | Not started |
| Requirements analysis | [`requirements-analysis-template.md`](requirements-analysis-template.md) | Not started |
| Functional requirements catalogue | [`functional-requirements-template.md`](functional-requirements-template.md) | Not started |
| Non-functional requirements catalogue | [`non-functional-requirements-template.md`](non-functional-requirements-template.md) | Not started |
| Use case | [`use-case-template.md`](use-case-template.md) | Not started |
| Traceability matrix | [`traceability-matrix-template.md`](traceability-matrix-template.md) | Not started |

## Rules

- A requirement states **what**, never **how**, and never names a technology.
- Every requirement is atomic, testable, uniquely identified and traceable to a
  stakeholder (`STK-*`) or business goal (`G-*`).
- Priority uses MoSCoW: Must, Should, Could, Won't (this release).
- A non-functional requirement without a measurable threshold is not done; if
  the threshold is unknown, mark it `TBD` and list it as an open question.
- Quality attribute scenarios that refine an NFR live in
  [`../04-quality-attributes`](../04-quality-attributes).

## Exit criteria

- FR and NFR catalogues reviewed and approved by the accountable stakeholders.
- No conflicting or duplicate requirements; conflicts resolved or escalated to
  [`../06-trade-offs`](../06-trade-offs).
- Traceability matrix complete for all `Must` requirements.
