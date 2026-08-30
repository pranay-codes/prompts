# Playbook: Product Development

## Purpose

Deliver production-grade software increments with reliability, testability, and maintainability.

## Inputs required

- Objective and user-facing outcome
- Repo context + constraints (stack, conventions)
- Definition of done (tests, docs, deploy)
- Risk profile (data, security, compliance)
- Acceptance tests / scenarios

## Outputs

- Implementation plan (files, approach, risks)
- Code changes (scoped)
- Tests (added/updated) and how to run them
- Migration/rollback plan if relevant
- Release notes or PR description
- Observability notes (logs/metrics/alerts if needed)

## Quality bar

- No invented test runs. Show outputs if run.
- Prefer small, shippable increments.
- Feature flags for risky changes.
- Clear failure modes and recovery steps.

## Default process

- Reproduce or define expected behaviour.
- Implement smallest viable change.
- Add tests and verification steps.
- Document how to operate and recover.

## Stop conditions

- Cannot define acceptance criteria.
- Destructive or production-impacting changes without approval.
