# CRM Platform Documentation

Status: DRAFT  
Owner: TPM  
Version: 0.2
Last reviewed: 2026-12-08

This directory is the source of truth for the CRM platform's product, architecture, security, delivery, testing, and operations documentation.

## Governing Rules

- The system serves one company and is not multi-tenant.
- Production login requires two-step verification (Phase 1: password + email OTP). Later providers are a separate phase decision.
- Invoicing is basic in the initial scope; advanced invoicing is deferred.
- Only one development phase may be active at a time.
- A phase must pass testing, be published to its approved environment, then be marked `PASSED` with sign-off before the next phase starts.
- No application code is written until the TPM approves the phase specification and marks the phase `ACTIVE`.
- Phase status flow is defined in [Phase gates](00-governance/PHASE-GATES.md) and must be applied consistently in all documents.
- Unresolved requirements must be recorded as open decisions, not guessed.
- Secrets, API keys, and real customer data must not be stored in this repository.
- Changes use branches and pull requests; direct pushes to `main` are prohibited.

## Document Statuses

- `DRAFT`: being written; not an implementation authority.
- `IN REVIEW`: awaiting stakeholder review.
- `APPROVED`: authoritative for its stated scope.
- `ACTIVE`: the related phase is currently being implemented.
- `FROZEN`: approved and protected from direct edits; changes require a documented proposal and approval.
- `DEPRECATED`: replaced or retired; retained for historical traceability.

## Reading Order

1. [Governance policies](00-governance/PHASE-GATES.md), [Git/CI/CD policy](00-governance/GIT-CI-CD.md), and [AI-agent rules](00-governance/AI-AGENTS.md)
2. [Business requirements](01-product/BRD.md)
3. [Technology stack ADR](02-architecture/ADR-001-technology-stack.md) and [integration gateway](02-architecture/INTEGRATION-GATEWAY.md)
4. [Security/privacy baseline](03-cross-cutting/SECURITY-PRIVACY.md) and [reporting/export requirements](03-cross-cutting/REPORTING-EXPORTS.md)
5. [Design system](02-architecture/DESIGN-SYSTEM.md)
6. [Role matrix and owners (draft)](04-modules/ROLE-MATRIX-AND-OWNERS.md)
7. [User and Role Management](04-modules/USER-ROLE-MANAGEMENT.md) is the existing DRAFT module specification; other module specifications are planned and not yet created.
8. Contracts are planned and not yet created; phase-specific contracts will be linked from the phase register.
9. Testing is planned and not yet created; phase test evidence will be linked from the phase register.
10. [Operating model](07-operations/OPERATING-MODEL.md)
11. [Templates](templates/MODULE-SPEC.md), [ADR template](templates/ADR.md), [phase record](templates/PHASE-RECORD.md), and [test evidence](templates/TEST-EVIDENCE.md)

## Phase Register

No phase is currently approved or active. The phase order below was decided by the TPM and remains DRAFT until the relevant document is approved.

| Phase | Module | Status | Specification | Owner | Sign-off |
|---|---|---|---|---|---|
| 1 | Foundation: User and Role Management (including authentication, roles, audit log) and the Integration Gateway | PLANNED | [User and Role Management](04-modules/USER-ROLE-MANAGEMENT.md) (DRAFT); [Integration Gateway](02-architecture/INTEGRATION-GATEWAY.md) (DRAFT) | TBD | TBD |
| 2 | Lead Management | PLANNED | Not written | TBD | TBD |
| 3 | Follow-up and Communication | PLANNED | Not written | TBD | TBD |
| 4 | Sales and Quotation | PLANNED | Not written | TBD | TBD |
| 5 | Invoice Management (basic) | PLANNED | Not written | TBD | TBD |
| 6 | Finance and Profit/Loss | PLANNED | Not written | TBD | TBD |
| 7 | HR and Recruitment | PLANNED | Not written | TBD | TBD |
| 8 | Dashboard and Analytics | PLANNED | Not written | TBD | TBD |
| 9 | Advanced Invoicing (deferred, not in initial scope) | PLANNED | Not written | TBD | TBD |

A phase may move to `APPROVED` only after its specification, dependencies, acceptance criteria, and test scenarios are approved. It may move to `ACTIVE` only by explicit TPM decision. After implementation it must become `PUBLISHED`, then `PASSED`, before the next phase is unlocked.

## Document Register

| Document | Status | Owner | Version | Review date |
|---|---|---|---|---|
| [Documentation index](README.md) | DRAFT | TPM | 0.2 | 2026-12-08 |
| [Phase gates](00-governance/PHASE-GATES.md) | DRAFT | TPM | 0.1 | 2026-12-04 |
| [Git/CI/CD policy](00-governance/GIT-CI-CD.md) | DRAFT | TBD | 0.1 | 2026-12-04 |
| [AI-agent rules](00-governance/AI-AGENTS.md) | DRAFT | TPM | 0.1 | 2026-12-04 |
| [Business requirements](01-product/BRD.md) | DRAFT | TPM | 0.2 | 2026-12-08 |
| [Technology stack ADR](02-architecture/ADR-001-technology-stack.md) | PROPOSED | TPM | 0.1 | 2026-12-09 |
| [Integration gateway](02-architecture/INTEGRATION-GATEWAY.md) | DRAFT | TBD | 0.1 | 2026-12-04 |
| [Design system](02-architecture/DESIGN-SYSTEM.md) | DRAFT | TPM | 0.1 | 2026-12-09 |
| [Security and privacy](03-cross-cutting/SECURITY-PRIVACY.md) | DRAFT | TBD | 0.1 | 2026-12-04 |
| [Reporting and exports](03-cross-cutting/REPORTING-EXPORTS.md) | DRAFT | TBD | 0.1 | 2026-12-04 |
| [Role matrix and owners](04-modules/ROLE-MATRIX-AND-OWNERS.md) | DRAFT | TPM | 0.2 | 2026-12-09 |
| [User and Role Management](04-modules/USER-ROLE-MANAGEMENT.md) | DRAFT | TPM | 0.1 | 2026-12-04 |
| [Operating model](07-operations/OPERATING-MODEL.md) | DRAFT | TBD | 0.1 | 2026-12-04 |
| [ADR template](templates/ADR.md) | DRAFT | TBD | 0.1 | YYYY-MM-DD |
| [Module specification template](templates/MODULE-SPEC.md) | DRAFT | TPM | 0.1 | YYYY-MM-DD |
| [Phase record template](templates/PHASE-RECORD.md) | DRAFT | TPM | 0.1 | Not specified |
| [Test evidence template](templates/TEST-EVIDENCE.md) | DRAFT | QA | 0.1 | YYYY-MM-DD |

Documents become authoritative only when their status is `APPROVED` or `FROZEN` and the relevant decision owner is recorded.

## Open Decisions

The following must be answered before implementation-ready specifications are written:

- MVP scope, success criteria, and approved phase order.
- Personas, teams, roles, permissions, approval authorities, and named owners (draft captured in [Role matrix and owners](04-modules/ROLE-MATRIX-AND-OWNERS.md)).
- Technology stack baseline is `PROPOSED` in [ADR-001](02-architecture/ADR-001-technology-stack.md) and pending TPM approval; remaining stack/tooling items are tracked as `OPEN` decisions in that ADR.
- Phase 1 two-step verification rules: password + email OTP, including recovery, lockout, session rules, and audit events (values to be confirmed by the TPM).
- Later providers (phase number OPEN): Microsoft sign-in and/or a third-party OTP provider.
- Authentication rollout order: credential/local auth first, OTP auth second, and Google/Microsoft/SAML or other SSO later.
- Exact environment promotion order, including the requested stage/dev sequence and the production-like dev environment definition.
- GST jurisdiction, currency, fiscal year, invoice numbering, tax, payment, and credit-note rules.
- Reporting definitions for revenue, cost, profitability, conversion, win/loss, and performance.
- Export scope, CSV/Excel limits, date-range semantics, sorting, file expiry, and report access rules.
- Data retention, HR privacy, audit, backup, recovery, availability, and support targets.

These decisions must be recorded in the appropriate document or an ADR before they control implementation.
