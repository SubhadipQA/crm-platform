# Phase Gate Policy

Status: DRAFT  
Owner: TPM  
Version: 0.1  
Last reviewed: 2026-12-04

## Purpose

Ensure each module is specified, built, tested, and accepted before the next module begins.

## Status Flow

`PLANNED` -> `SPEC IN PROGRESS` -> `IN REVIEW` -> `APPROVED` -> `ACTIVE` -> `BUILD COMPLETE` -> `TEST COMPLETE` -> `SIGNED OFF` -> `FROZEN`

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
- TPM and required business/technical approvers sign off.

## Enforcement

Only one phase may be `ACTIVE`. A later phase cannot enter implementation while the current phase is incomplete. Any exception requires a written TPM decision and a documented impact assessment.
