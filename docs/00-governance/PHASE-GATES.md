# Phase Gate Policy

Status: DRAFT  
Owner: TPM  
Version: 0.1  
Last reviewed: 2026-12-04

## Purpose

Ensure each module is specified, built, tested, and accepted before the next module begins.

## Status Flow

`PLANNED` -> `SPEC IN PROGRESS` -> `IN REVIEW` -> `APPROVED` -> `ACTIVE` -> `BUILD COMPLETE` -> `TEST COMPLETE` -> `PUBLISHED` -> `PASSED` -> `FROZEN`

`BLOCKED`, `REJECTED`, and `DEPRECATED` may be used with a reason and owner.

## Entry Gate: APPROVED to ACTIVE

- Scope and exclusions are explicit.
- Actors, permissions, workflows, fields, states, validations, and error behavior are defined.
- Dependencies and integration contracts are identified.
- Security, privacy, migration, and operational impacts are reviewed.
- Acceptance criteria and test scenarios exist.
- The specification version and approver are recorded.
- The TPM explicitly marks the phase `ACTIVE`.

## Exit Gate: ACTIVE to FROZEN

- Implementation pull requests are reviewed and merged.
- Acceptance, regression, security, and integration tests pass as applicable.
- Test evidence is linked to requirement IDs.
- Open defects and risks have an approved disposition.
- Migration, rollback, monitoring, and support procedures are documented where applicable.
- User and administrator documentation is updated.

Note: Sign-off is recorded at `PASSED` (after `PUBLISHED`), as defined in the gate below.

## Passed and Published Gate

- `PUBLISHED` means the tested phase has been deployed or released to the approved target environment using the release process.
- `PASSED` means the published phase has completed final acceptance review, all required test evidence is linked to the phase record, and TPM sign-off is recorded.
- The next phase cannot become `ACTIVE` until the current phase is `PUBLISHED`, then `PASSED`, with sign-off recorded.
- Publication must not change a phase back to implementation without a documented change decision and impact assessment.

## Enforcement

Only one phase may be `ACTIVE`. A later phase cannot enter implementation while the current phase is incomplete, untested, or unpublished. Any exception requires a written TPM decision and a documented impact assessment.

## Final 2FA Integration Gate

The account and role phase may be built and tested without the third-party 2FA provider integration. The final production release remains blocked until the cross-module 2FA integration is configured, security-tested, and signed off.

The final gate must verify provider configuration through approved secret management, enrollment, recovery, lockout, session behavior, administrator reset, audit events, failure handling, and proof that production login cannot bypass 2FA. This gate is an integration milestone, not permission to skip 2FA.
