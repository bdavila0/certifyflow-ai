# 12 — Security review

Purpose: identify threats to CertifyFlow, define the controls that mitigate
them, and record the outcome of security reviews.

Certificate authenticity, tamper evidence, revocation and the protection of
participants' personal data are the central concerns of this phase.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Threat model | [`threat-model-template.md`](threat-model-template.md) | Not started |
| Security requirements and controls | [`security-controls-template.md`](security-controls-template.md) | Not started |
| Security review report | [`security-review-template.md`](security-review-template.md) | Not started |

## Rules

- Threats are identified per data flow, using STRIDE, against the C4 views.
- Every accepted risk is signed off by a named owner.
- Controls trace to `NFR-*` / `CON-*` and are verified by `TC-*`.
- Findings are rated with an agreed scale and have remediation owners and dates.

## Exit criteria

- Threat model covers all trust boundaries in the container view.
- No open High or Critical finding without an accepted, signed-off risk.
