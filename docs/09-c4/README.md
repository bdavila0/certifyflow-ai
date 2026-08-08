# 09 — C4 architecture

The architecture is documented with the C4 model at increasing levels of
detail. Diagrams are written as Mermaid code blocks so they are reviewable in
pull requests.

## Levels

| Level | Diagram | Audience | Template |
| ----- | ------- | -------- | -------- |
| 1 | System context | everyone | [`c4-level1-context-template.md`](c4-level1-context-template.md) |
| 2 | Containers | technical stakeholders | [`c4-level2-container-template.md`](c4-level2-container-template.md) |
| 3 | Components | developers | [`c4-level3-component-template.md`](c4-level3-component-template.md) |
| 4 | Code | developers, generated on demand | [`c4-level4-code-template.md`](c4-level4-code-template.md) |

## Rules

- Level 2 and below describe responsibilities and interaction styles. Boxes are
  **not** labelled with products or frameworks until an ADR selects them; use
  `Technology: TBD (see ADR-x)`.
- Every element in a diagram appears in the element catalogue of that document
  with a one-line responsibility.
- A diagram without a legend and a catalogue is incomplete.
- Level 4 is produced only where the code structure is not obvious.

## Supplementary

- [`dynamic-diagram-template.md`](dynamic-diagram-template.md) for runtime
  scenarios (issuance, verification).
- [`deployment-diagram-template.md`](deployment-diagram-template.md) for
  mapping containers to environments.
