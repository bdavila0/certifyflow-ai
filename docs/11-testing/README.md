# 11 — Testing

Purpose: define how the system will be verified against requirements and
quality attribute scenarios. Test tooling is not selected here; strategy and
cases are technology-neutral.

## Artifacts

| Artifact | Template | Status |
| -------- | -------- | ------ |
| Test strategy | [`test-strategy-template.md`](test-strategy-template.md) | Not started |
| Test plan | [`test-plan-template.md`](test-plan-template.md) | Not started |
| Test case | [`test-case-template.md`](test-case-template.md) | Not started |

## Rules

- Every `Must` requirement has at least one test case; every (H, H) quality
  attribute scenario has a verification approach.
- Test cases carry `TC-*` identifiers and cite the requirement they verify.
- Quality gates are defined before implementation starts, not after.

## Exit criteria

- Strategy approved, coverage of `Must` requirements demonstrated in the
  traceability matrix, and entry/exit criteria agreed for each test level.
