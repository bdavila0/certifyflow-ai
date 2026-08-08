# AGENTS.md — working agreements

This file is the contract for everyone working in this repository: human
engineers and AI agents alike. Read it before making any change.

## Project

CertifyFlow — a platform for managing courses, training events, participants,
attendance, and digital certificates.

## Current phase

**Documentation only.** The repository is in the documentation and structure
phase of the lifecycle described in [`README.md`](README.md).

## Hard rules

1. **Do not implement the application.** No application source code, no
   scaffolding, no framework initialisation.
2. **Do not choose a technology stack.** Languages, frameworks, databases,
   cloud providers and messaging technologies remain undecided. Write
   documentation in technology-neutral terms (say "relational store", not
   "PostgreSQL").
3. **Do not make architectural decisions without documenting them.** Every
   decision that constrains the solution must land as an ADR in
   [`docs/08-adr`](docs/08-adr) using [`docs/08-adr/adr-template.md`](docs/08-adr/adr-template.md).
4. **Do not invent facts.** If a stakeholder, requirement, metric or
   regulation is unknown, write `TBD` and add it to the open questions section
   of the document. Unverified content must be marked as an assumption.
5. **Respect phase order.** A document must not depend on outputs of a later
   phase. Requirements do not assume a design; design does not assume an
   implementation.

## How to add documentation

1. Find the phase folder for the work (see the table in `README.md`).
2. Copy the template in that folder; do not edit the template in place.
3. Name files in `kebab-case.md`, prefixed with an identifier where the folder
   defines one (for example `ADR-0002-certificate-storage.md`).
4. Link the new document from the phase folder's `README.md` index.
5. Keep every artifact traceable: reference the IDs it derives from
   (`STK-*`, `FR-*`, `NFR-*`, `QA-*`, `CON-*`, `ADR-*`, `TC-*`).

## Identifier conventions

| Prefix | Artifact                     | Folder |
| ------ | ---------------------------- | ------ |
| `STK`  | Stakeholder                  | `docs/02-stakeholders` |
| `FR`   | Functional requirement       | `docs/03-requirements` |
| `NFR`  | Non-functional requirement   | `docs/03-requirements` |
| `QA`   | Quality attribute scenario   | `docs/04-quality-attributes` |
| `CON`  | Constraint                   | `docs/05-constraints` |
| `TRD`  | Trade-off analysis           | `docs/06-trade-offs` |
| `ADR`  | Architecture decision record | `docs/08-adr` |
| `RISK` | Risk                         | `docs/13-architecture-review` |
| `TC`   | Test case                    | `docs/11-testing` |

Identifiers are never reused or renumbered. Superseded artifacts keep their ID
and are marked `Superseded by <ID>`.

## Document conventions

- Markdown, one sentence per line where practical, so diffs stay readable.
- Diagrams as Mermaid code blocks — no binary image files.
- Every document starts with the metadata block used by the templates
  (status, owner, last updated, related artifacts).
- Status values: `Draft`, `In review`, `Approved`, `Superseded`.
- Write in English.

## Definition of done for a documentation change

- The document follows its template and has no unfilled placeholder except
  explicit `TBD` entries listed as open questions.
- Traceability links to upstream artifacts are present.
- The phase folder index links to the document.
- Any decision embedded in the change has a corresponding ADR.
- A pull request states which lifecycle phase the change advances.

## Pull requests

- One lifecycle concern per pull request.
- The description says what was added, which phase it belongs to, and which
  open questions remain.
- Documentation changes need at least one reviewer acting as architect.

## Out of scope until further notice

Build tooling, CI pipelines, dependency manifests, infrastructure as code,
and anything that implies a technology choice.
