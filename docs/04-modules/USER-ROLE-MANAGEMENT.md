# User and Role Management

Status: DRAFT  
Owner: TPM  
Version: 0.1  
Phase: 1  
Last reviewed: 2026-12-04

## Phase State

This specification is not approved and the phase is not `ACTIVE`. Application code must not be written until the TPM approves this specification and explicitly marks Phase 1 `ACTIVE`.

## 1. Goal and Scope

Provide secure internal accounts and controlled access for administrators, employees, sales users, HR users, finance users, and other approved company users.

The initial scope includes:

- Account creation, activation, suspension, and deactivation.
- User login and session access for approved non-production development and test environments.
- Role-based and module-wise access control.
- Employee team membership and lead-assignment eligibility.
- Activity tracking for security-sensitive and business actions.
- Administrative account and permission management.

Out of scope unless separately approved:

- Multi-company or tenant administration.
- Public self-registration.
- Advanced workforce, payroll, attendance, or performance-management features.
- External customer or candidate login accounts.
- Later login providers (Microsoft sign-in and/or a third-party OTP provider). The phase number is an open TPM decision.

## 2. Actors and Permissions

| Actor | Initial responsibility |
|---|---|
| Administrator | Manage accounts, roles, module access, teams, and security settings within approved limits. |
| Employee | Use the modules and actions granted by assigned roles. |
| TPM | Approve the specification and phase gate; not necessarily an application role. |
| Security or operations administrator | Support account recovery, security events, and operational controls if this role is approved. |

The final role matrix must define permissions at minimum for:

- User and role administration.
- Lead viewing, creation, assignment, reassignment, and export.
- Follow-up, calling, email, templates, and notes.
- Quotations, approvals, sending, and deal status changes.
- Recruitment and sensitive candidate-file access.
- Finance, invoices, payments, credit notes, and exports.
- Dashboards and report exports.
- Audit and security-event viewing.

A user must receive only the minimum module and action access required for their job. Permission changes must record the administrator, affected user, previous value, new value, reason if required, and timestamp.

## 3. Account Lifecycle

The account lifecycle must support these states unless the approved decision changes them:

`INVITED` -> `ACTIVE` -> `SUSPENDED` -> `DEACTIVATED`

Rules:

- Only an authorized administrator may create, activate, suspend, or deactivate an account.
- A deactivated user cannot log in or perform new actions.
- Existing records owned by a deactivated user must remain attributable and must support approved reassignment.
- Account identifiers must not be reused if that would break audit history.
- Administrative actions must be auditable.
  

## 4. Login and Two-Step Verification

TPM decision (Phase 1, DRAFT): Phase 1 login is email + password (first factor) plus an OTP sent to the user's email (second factor).

Later providers (phase number OPEN): Microsoft sign-in and/or a third-party OTP provider.

Requirements:

- The system must not use a pending-second-factor account state.
- Every production login must require the configured second factor.
- Non-production environments must still use restricted access and must not use production data.

Proposed requirements (TPM confirmation required):

- Production stays blocked until Phase 1 login + email OTP tests pass and the required test evidence is recorded.
- Define recovery, lockout, session lifetime and idle timeout, administrator reset, password policy, and lost-access procedures before Phase 1 can be approved.

### Proposed Login Security Rules (TPM confirmation required)

The values below are proposed defaults and require TPM confirmation:

- Session lifetime: 8 hours.
- Idle timeout: 30 minutes.
- Lockout: lock account for 15 minutes after 10 failed OTP verifications within 30 minutes.
- Recovery: admin-assisted reset only (no self-service recovery) until a later provider is approved.
- Administrator reset: admin can force password reset and invalidate active sessions; action must be audited.
- Password policy: minimum 12 characters; require a mix of upper/lower/number/symbol; forbid reuse of last 5 passwords.
- Lost-access procedures: documented admin workflow for "lost email access" and "device lost" scenarios, including identity verification steps and audit.

## 5. Authentication Roadmap

Authentication methods will be introduced in this order:

1. **Phase 1 Two-Step Verification (TPM decision, DRAFT):** work-email + password (first factor) plus a one-time password (OTP) sent to the user's email (second factor).
2. **Later providers (phase number OPEN):** Microsoft sign-in and/or a third-party OTP provider.

Later providers must not be added by assumption. Their phase number must be confirmed by the TPM.

The Phase 1 email OTP is the two-step verification method for Phase 1. Later provider-based login changes require a separate approved phase decision.

### Phase 1 Email OTP Rules (TPM decision, DRAFT)

The values below are proposed defaults and require TPM confirmation:

- OTP expiry: 10 minutes.
- One-time use: OTP invalidated immediately after successful verification.
- Max wrong attempts per OTP: 5.
- Resend limit: 3 resends per 15 minutes per user.
- Storage: store a hashed OTP value (never store plaintext OTP), with a per-OTP salt, plus expiry timestamp.
- Audit events: OTP requested, OTP sent (success/failure), OTP verified (success/failure), OTP expired, account temporarily locked due to OTP failures.

## 6. Roles, Modules, and Teams

The system shall support:

- Assigning one or more approved roles to a user, if multiple roles are permitted.
- Granting module access through roles rather than unmanaged individual exceptions where possible.
- Restricting sensitive actions separately from read access.
- Assigning users to sales, HR, finance, or other approved teams.
- Defining whether team membership affects record visibility, assignment eligibility, approval authority, or reporting.
- Recording effective dates for role and team changes if required.

The final permission model must distinguish at least:

- View.
- Create.
- Edit.
- Delete or archive.
- Assign or reassign.
- Approve.
- Send externally.
- Export.
- Manage configuration.
- View audit or sensitive files.

Draft inputs:

- Proposed roles and owner placeholders are tracked in [Role Matrix and Ownership](ROLE-MATRIX-AND-OWNERS.md) (DRAFT).

### Role and Permission Matrix (TPM to Fill)

This table is populated from [Role Matrix and Ownership](ROLE-MATRIX-AND-OWNERS.md) (DRAFT).

Notes:

- "(own)" indicates the record-visibility constraint from the role matrix (own records only).
- Where the role matrix uses `A` (approve or assign), this table uses `Assign/Reassign` for Leads and `Approve` for Quotations and HR recruitment.

| Role | Module | View | Create | Edit | Delete/Archive | Assign/Reassign | Approve | Send externally | Export | Manage configuration | View audit/sensitive files |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Admin | Users and roles | V | C | E | - | - | - | - | - | - | - |
| Admin | Leads | V | - | - | - | - | - | - | X | - | - |
| Admin | Follow-up and communication | V | - | - | - | - | - | - | X | - | - |
| Admin | Quotations | V | - | - | - | - | - | - | X | - | - |
| Admin | Invoices | V | - | - | - | - | - | - | X | - | - |
| Admin | Finance and P&L | V | - | - | - | - | - | - | X | - | - |
| Admin | HR and recruitment (summaries only) | V | - | - | - | - | - | - | X | - | - |
| Admin | Dashboards and reports (all) | V | - | - | - | - | - | - | X | - | - |
| Admin | Audit log | V | - | - | - | - | - | - | - | - | V |
| Sales Manager | Leads | V | C | E | - | A | - | - | X | - | - |
| Sales Manager | Follow-up and communication | V | C | E | - | - | - | S | - | - | - |
| Sales Manager | Quotations | V | C | E | - | - | A | S | X | - | - |
| Sales Manager | Invoices | V | - | - | - | - | - | - | - | - | - |
| Sales Manager | Dashboards and reports (sales) | V | - | - | - | - | - | - | X | - | - |
| Sales Executive | Leads (own) | V (own) | C | E (own) | - | - | - | - | - | - | - |
| Sales Executive | Follow-up and communication (own) | V (own) | C | E (own) | - | - | - | S | - | - | - |
| Sales Executive | Quotations (own) | V (own) | C | E (own) | - | - | - | S | - | - | - |
| Sales Executive | Dashboards and reports (own) | V (own) | - | - | - | - | - | - | - | - | - |
| HR | HR and recruitment | V | C | E | - | - | A | - | X | - | - |
| HR | Candidate CVs (sensitive) | V | - | - | - | - | - | - | - | - | V |
| HR | Dashboards and reports (HR) | V | - | - | - | - | - | - | X | - | - |
| Finance | Quotations | V | - | - | - | - | - | - | - | - | - |
| Finance | Invoices | V | C | E | - | - | - | S | X | - | - |
| Finance | Finance and P&L | V | C | E | - | - | - | - | X | - | - |
| Finance | Dashboards and reports (finance) | V | - | - | - | - | - | - | X | - | - |
| Management (view only) | Leads | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | Follow-up and communication | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | Quotations | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | Invoices | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | Finance and P&L | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | HR and recruitment (summaries only) | V | - | - | - | - | - | - | - | - | - |
| Management (view only) | Dashboards and reports | V | - | - | - | - | - | - | X | - | - |

## 7. Employee Assignment

The system shall maintain whether an employee is eligible for lead assignment and which team or teams they belong to.

The detailed lead-assignment behavior is owned by the Lead Management specification, but this phase must provide the identity, team, active-status, and eligibility information it needs.

Assignment rules, including automatic distribution, workload balancing, reassignment, absence handling, and manager override, remain open decisions.

## 8. Activity and Audit Tracking

The system shall record, at minimum:

- Login, logout, failed login, email OTP requested/sent/verified (success/failure), recovery, and lockout events.
- Account creation, activation, suspension, deactivation, and reset events.
- Role, permission, team, and assignment-eligibility changes.
- Administrative access to sensitive user or security information.
- Export and report-access events where applicable.

Each event must identify the actor, action, target, result, timestamp, and correlation or request identifier where available. The final security design must define retention, access, timezone, immutability, and search requirements.

## 9. Data and Validation

The final data design must define the fields and validation for:

- User identifier and display name.
- Work email and contact details.
- Employee identifier and team.
- Account status.
- Role assignments and module permissions.
- Lead-assignment eligibility.
- Two-step verification state and recovery metadata.
- Created, updated, activated, suspended, and deactivated timestamps.
- Last successful and failed login information.

Secrets, passwords, recovery codes, and factor secrets must never be stored in plaintext or committed to source control.

## 10. API and Integration Requirements

Any API or administrative interface must:

- Require authenticated and authorized access.
- Apply server-side permission checks on every protected action.
- Prevent privilege escalation through client-controlled role or permission values.
- Use consistent validation and error responses.
- Record security-relevant failures and administrative changes.
- Follow the approved gateway, rate-limit, audit, and observability requirements.

No provider-specific identity integration is assumed in this draft.

## 11. Acceptance Criteria

- `USER-AC-001`: An authorized administrator can create an internal user account with the required identity and team information.
- `USER-AC-002`: An unauthorized user cannot create, modify, suspend, or deactivate accounts.
- `USER-AC-003`: A suspended or deactivated account cannot start a new authenticated session.
- `USER-AC-004`: A user can access only the modules and actions granted by the approved role matrix.
- `USER-AC-005`: Permission changes take effect according to the approved session and revocation rules.
- `USER-AC-006`: Lead-assignment eligibility and team membership are available to the approved assignment workflow.
- `USER-AC-007`: Account, authentication, role, permission, team, and security events are recorded with the required audit fields.
- `USER-AC-008`: Sensitive credentials are protected according to the approved security design.
- `USER-AC-009`: The final production gate rejects release if a production login can bypass two-step verification.
- `USER-AC-010`: The final integration test proves approved enrollment, recovery, lockout, session, and administrator-reset behavior.
- `USER-AC-011`: Credential authentication works in the approved initial environments before OTP or SSO is enabled.
- `USER-AC-012`: Email OTP second factor works after its approved configuration is enabled, without changing role and permission behavior.
- `USER-AC-013`: Later SSO providers remain disabled until their individual integration specifications are approved.

## 12. Test Scenarios

The phase test plan must cover:

- Account creation, invitation, activation, suspension, deactivation, and reactivation rules.
- Valid and invalid non-production login, session expiry, and logout flows.
- Final-phase valid and invalid two-step verification, recovery, lockout, and administrator-reset flows.
- Role and module permission allow/deny cases.
- Privilege-escalation and direct API authorization attempts.
- Team membership and assignment-eligibility changes.
- Audit completeness, access control, retention, and tamper-resistance requirements.
- Regression checks for access to every later module boundary.
- Security testing for secrets, session handling, rate limits, and sensitive data exposure.
- Credential authentication tests before OTP enablement.
- OTP expiry, retry, delivery failure, replay, and audit tests after OTP enablement.
- Provider-specific SSO tests only when a later SSO integration phase is approved.

## 13. Dependencies and Open Decisions

This specification depends on the following decisions before approval:

- Approved role and permission matrix.
- Later login providers (Microsoft sign-in and/or a third-party OTP provider), including enrollment, recovery, lockout, and session rules; phase number is an open TPM decision.
- Account invitation and employee lifecycle rules.
- Team structure and assignment-eligibility rules.
- Identity data fields and employee identifier policy.
- Audit retention, timezone, search, and access rules.
- Password, session, device, and administrator-reset policy.
- Technology stack, identity provider, environments, and operational owner.
- Required availability, recovery, and support targets.
- Approved order and environment promotion rules for credential auth, OTP auth, and later SSO integrations.

## 14. Approval

- TPM approval:
- Business approval:
- Technical approval:
- QA approval:
- Approved version:
- Phase marked `ACTIVE`:
- Sign-off date:
