# CertifyFlow

CertifyFlow is a platform for managing courses, training events, participants,
attendance, and digital certificates.

> **Project status: documentation phase.**
> No technology stack has been chosen and no application code exists yet.
> The current goal is to establish the software engineering documentation and
> project structure that will guide the implementation.

## Scope of this repository (today)

- Software engineering documentation under [`docs/`](docs/).
- Templates for the main architectural artifacts.
- Working agreements for humans and AI agents in [`AGENTS.md`](AGENTS.md).

## Development lifecycle

The system is developed following this lifecycle. Each phase produces
documentation that lives in the matching folder.

| #  | Phase                        | Folder |
| -- | ---------------------------- | ------ |
| 1  | Discovery                    | [`docs/01-discovery`](docs/01-discovery) |
| 2  | Stakeholder Identification   | [`docs/02-stakeholders`](docs/02-stakeholders) |
| 3  | Requirements Elicitation     | [`docs/03-requirements`](docs/03-requirements) |
| 4  | Requirements Analysis        | [`docs/03-requirements`](docs/03-requirements) |
| 5  | Functional Requirements      | [`docs/03-requirements`](docs/03-requirements) |
| 6  | Non-Functional Requirements  | [`docs/03-requirements`](docs/03-requirements) |
| 7  | Quality Attributes           | [`docs/04-quality-attributes`](docs/04-quality-attributes) |
| 8  | Constraints                  | [`docs/05-constraints`](docs/05-constraints) |
| 9  | Trade-off Analysis           | [`docs/06-trade-offs`](docs/06-trade-offs) |
| 10 | Architecture Design          | [`docs/07-architecture`](docs/07-architecture) |
| 11 | Architecture Decision Records| [`docs/08-adr`](docs/08-adr) |
| 12 | C4 Architecture              | [`docs/09-c4`](docs/09-c4) |
| 13 | Detailed Design              | [`docs/10-design`](docs/10-design) |
| 14 | Implementation               | _not started_ |
| 15 | Testing                      | [`docs/11-testing`](docs/11-testing) |
| 16 | Security Review              | [`docs/12-security`](docs/12-security) |
| 17 | Architecture Review          | [`docs/13-architecture-review`](docs/13-architecture-review) |

## Repository structure

```
docs/
  01-discovery/              problem space, vision, glossary
  02-stakeholders/           stakeholder register, personas
  03-requirements/           elicitation, analysis, FR, NFR
  04-quality-attributes/     quality attribute scenarios
  05-constraints/            technical, business, regulatory constraints
  06-trade-offs/             options compared and rationale
  07-architecture/           architecture overview and views
  08-adr/                    architecture decision records
  09-c4/                     context, container, component, code views
  10-design/                 detailed design, data model, API design
  11-testing/                test strategy, plans, cases
  12-security/               threat model, security review
  13-architecture-review/    architecture evaluation (ATAM-style)
README.md
AGENTS.md
```

## How to contribute

1. Read [`AGENTS.md`](AGENTS.md) first — it defines the working rules.
2. Copy the relevant template from the phase folder and fill it in.
3. Any architectural decision must be recorded as an ADR in
   [`docs/08-adr`](docs/08-adr) before it is treated as agreed.
4. Open a pull request describing which lifecycle phase the change advances.

## Getting started

Nothing to build or run yet. Documentation is plain Markdown; diagrams use
[Mermaid](https://mermaid.js.org/), which renders natively on GitHub.
