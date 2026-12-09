# Role Matrix and Ownership (Draft)

Status: DRAFT  
Owner: TPM  
Version: 0.2  
Last reviewed: 2026-12-09

## Purpose

Record the proposed roles, the rough access of each role, and the named owners needed before Phase 1 can be approved. This is input for the final permission matrix in [User and Role Management](USER-ROLE-MANAGEMENT.md). It is not an approved matrix. Agents must not treat any value here as decided until the TPM marks it `CONFIRMED`.

## 1. Proposed Roles

| Role | Description | Status |
|---|---|---|
| Admin | Manages users, roles, teams and settings | CONFIRMED |
| Sales Manager | Leads the sales team and approves quotations | CONFIRMED |
| Sales Executive | Works on leads, follow-ups and quotations | CONFIRMED |
| HR | Handles recruitment and candidate files | CONFIRMED |
| Finance | Handles invoices, payments and profit/loss | CONFIRMED |
| Management (view only) | Views dashboards and reports only | CONFIRMED |

## 2. Rough Access by Module

Legend: V = view, C = create, E = edit, A = approve or assign, S = send externally (email), X = export, `-` = no access.

| Module | Admin | Sales Manager | Sales Executive | HR | Finance | Management |
|---|---|---|---|---|---|---|
| Users and roles | V C E | - | - | - | - | - |
| Leads | V X | V C E A X | V C E (own leads) | - | - | V |
| Follow-up and communication | V X | V C E S | V C E S (own) | - | - | V |
| Quotations | V X | V C E A S X | V C E S (own) | - | V | V |
| Invoices | V X | V | - | - | V C E S X | V |
| Finance and P&L | V X | - | - | - | V C E X | V |
| HR and recruitment (Admin: summaries only) | V X | - | - | V C E A X | - | V |
| Candidate CVs (sensitive) | - | - | - | V | - | - |
| Dashboards and reports | V X (all) | V X (sales) | V (own) | V X (HR) | V X (finance) | V X |
| Audit log | V | - | - | - | - | - |

Notes:

- Admin can view and export all business data except candidate CV files and detailed finance records. Admin sees HR and finance summaries only.
- Admin cannot create or edit business records such as leads, quotations or invoices.
- Every export is audited (see [reporting and exports](../03-cross-cutting/REPORTING-EXPORTS.md)).
- Sales Executive cannot export.

## 3. TPM Decisions

| # | Question | TPM answer | Status |
|---|---|---|---|
| 1 | Should Admin see business data such as leads, or only manage accounts? | Yes, view and export only. Admin cannot see candidate CVs or detailed finance records. | CONFIRMED |
| 2 | Can a Sales Executive see only their own leads, or the whole team's? | Own leads only. Sales Manager sees the whole team. | CONFIRMED |
| 3 | Who is allowed to export data? | Admin, Sales Manager, Finance, HR and Management, each for their own module scope. Sales Executive cannot export. All exports are audited. | CONFIRMED |
| 4 | Are extra roles needed? | No extra roles in Phase 1. Revisit later if needed. | CONFIRMED |
| 5 | Can one person hold more than one role? | Yes. Only an Admin can assign multiple roles. | CONFIRMED |

## 4. Owners

Every owner must be a named person. Use the TPM's name if no one else is available and add "to be reassigned".

| Owner | Responsibility | Named person | Status |
|---|---|---|---|
| Gateway owner | Email, webhooks, API connections and imports working safely | | OPEN |
| Security owner | Passwords, OTP rules, audit log, access reviews | | OPEN |
| Production owner | Live system, releases, backups, rollback | | OPEN |
| Support owner | First contact when something breaks | | OPEN |
| Finance approver | Confirms invoice and profit/loss rules | | OPEN |
| HR data owner | Decides who may see candidate data and retention | | OPEN |

## 5. Approval

- TPM approval:
- Date:
- Version approved: