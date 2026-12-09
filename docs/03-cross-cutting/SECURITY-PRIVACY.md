# Security and Privacy Baseline

Status: DRAFT  
Owner: TBD  
Version: 0.1  
Last reviewed: 2026-12-04

## Mandatory Controls

- Two-step verification is required for every production login.
- TPM decision (Phase 1): login uses email + password (first factor) plus an OTP sent to the user's email (second factor).
- Later phases may introduce Microsoft sign-in and/or a third-party OTP provider (phase number is OPEN).
- Earlier non-production phases may use a documented temporary authentication method with restricted access and no production data.
- Access must follow least privilege and module-wise authorization.
- Every privileged, security-sensitive, financial, assignment, and status-changing action must be auditable.
- Secrets and credentials must be stored outside source control.
- External requests must use authenticated, authorized, rate-limited gateway paths.
- Uploaded CVs, invoices, and other files require controlled access and retention rules.
- Exported CSV and Excel files require permission checks, protected delivery, expiry rules, and audit records.
- Production data must not be used in development or tests without approved protection.

## Required Design Decisions

The final security design must define the two-step verification method and any providers, enrollment, recovery, lockout, device trust, session expiry, administrator reset, password policy, account lifecycle, encryption, key management, audit retention, HR privacy, incident response, and data deletion.

## Minimum Audit Events

At minimum, record login and two-step verification events (including email OTP events), account and role changes, permission changes, lead assignment, imports, quotation approval, invoice creation/change/status/payment actions, credit notes, exports, integration failures, and administrative access to sensitive files.

## Open Decisions

The exact role matrix, retention periods, regulatory obligations, security owner, incident targets, and approved providers are not yet defined.
