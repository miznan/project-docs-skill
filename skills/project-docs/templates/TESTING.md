# Testing

<!-- Real frameworks, real commands, real paths. Seed from ~/.claude/rules/common/testing.md if present. -->

**Coverage target:** {80%} · **Frameworks:** {unit / widget-component / integration / E2E}

## Test pyramid

| Level | Framework | Location | Runs on | What belongs here |
|---|---|---|---|---|
| Unit | | | host | pure logic, utils, data access |
| Component / widget | | | host | UI pieces in isolation |
| Integration | | | | DB, API, cross-module |
| E2E | | | {device / emulator / browser} | critical user journeys ([PRD](PRD.md#user-journeys)) |

## Commands

```bash
{run all}
{run one file}
{coverage}
{e2e}
```

## Workflow

- New feature or bug fix: write the failing test first, then the fix (TDD).
- Bug fix ships with a regression test that fails without the fix.
- Fix the implementation, not the test — unless the test is wrong.
- Arrange–Act–Assert; descriptive names (`returns empty list when no items match`).

## Test data and mocks

<!-- Fixtures location, in-memory DB, fakes vs mocks policy, seeded test accounts. -->

## Critical journeys covered by E2E

| Journey | Test file |
|---|---|
| UJ-1 | |

## CI

<!-- Which tests run where, required checks before merge. -->

## Open questions

- OQ-1 —
