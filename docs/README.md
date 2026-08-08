# CertifyFlow documentation

Documentation is organised by lifecycle phase. Each folder holds an index, the
artifacts produced in that phase, and the templates used to produce them.

| Folder | Phase | Key artifacts |
| ------ | ----- | ------------- |
| [`01-discovery`](01-discovery) | Discovery | problem statement, vision, scope, glossary |
| [`02-stakeholders`](02-stakeholders) | Stakeholder identification | stakeholder register, personas |
| [`03-requirements`](03-requirements) | Elicitation, analysis, FR, NFR | elicitation plan, FR catalogue, NFR catalogue, use cases |
| [`04-quality-attributes`](04-quality-attributes) | Quality attributes | quality attribute scenarios, utility tree |
| [`05-constraints`](05-constraints) | Constraints | constraint register |
| [`06-trade-offs`](06-trade-offs) | Trade-off analysis | option comparisons and rationale |
| [`07-architecture`](07-architecture) | Architecture design | architecture overview and views |
| [`08-adr`](08-adr) | Architecture decision records | ADR log |
| [`09-c4`](09-c4) | C4 architecture | context, container, component, code views |
| [`10-design`](10-design) | Detailed design | component design, data model, API design |
| [`11-testing`](11-testing) | Testing | test strategy, test plan, test cases |
| [`12-security`](12-security) | Security review | threat model, security review report |
| [`13-architecture-review`](13-architecture-review) | Architecture review | evaluation report, risk register |

## Traceability chain

```mermaid
flowchart LR
  D[Discovery] --> S[Stakeholders]
  S --> R[Requirements FR/NFR]
  R --> QA[Quality attributes]
  QA --> TRD[Trade-offs]
  CON[Constraints] --> TRD
  TRD --> ADR[ADRs]
  ADR --> ARCH[Architecture]
  ARCH --> C4[C4 views]
  C4 --> DES[Detailed design]
  DES --> TST[Testing]
  ARCH --> SEC[Security review]
  ARCH --> REV[Architecture review]
```

Every artifact references the identifiers it derives from, so a requirement can
be traced forward to a decision, a design element and a test case.

## Conventions

See [`../AGENTS.md`](../AGENTS.md) for identifier prefixes, statuses, naming and
the definition of done.
