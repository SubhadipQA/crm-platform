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

## Phase 1 Two-Step Verification Baseline

Phase 1 decision: login uses email + password (first factor) plus an OTP sent to the user's email (second factor).

Later providers (phase number OPEN): Microsoft sign-in and/or a third-party OTP provider.

The production release remains blocked until the approved Phase 1 login + email OTP flow has been security-tested and the required test evidence and sign-off are recorded.
