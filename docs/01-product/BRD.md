# Business Requirements Document

Status: DRAFT  
Owner: TPM  
Version: 0.2
Last reviewed: 2026-12-08

## 1. Purpose

Provide one internal platform for managing leads, communication, sales, recruitment, users, business performance, finance, and basic invoicing for a single company.

## 2. Business Outcomes

- Capture leads from multiple sources and assign them to employees.
- Maintain a complete, searchable history of calls, emails, follow-ups, notes, quotations, and sales activity.
- Support recruitment from candidate registration through interview and decision.
- Control access by employee, role, and module.
- Provide consistent business, sales, recruitment, and financial reporting.
- Produce GST-enabled basic invoices, deliver them by email, and record paid status with the payment date and reference.

## 3. Capability Requirements

### Lead Management

The system shall support lead creation from integrations, webhooks, APIs, CSV, Excel, and manual entry; source tracking; assignment; duplicate handling; status and pipeline management; and lead history.

### Follow-up and Communication

The system shall support direct calling and email, call and email history, follow-up scheduling, reminders, counts per lead, reusable email templates, template editing, notes, and communication history.

### Sales and Quotations

The system shall support quotations from leads or follow-ups, quotation templates, email delivery, status tracking, deal value, sales tracking, won/lost outcomes, win/loss reasons, sales notes, and negotiation history.

### HR and Recruitment

The system shall support candidate registration, CV upload and management, screening, shortlisting, rejection, interview scheduling, interview statuses, selected/rejected outcomes, recruitment pipeline, and reports.

### Users and Roles

The system shall support administrator and employee accounts, role-based permissions, module access, employee lead assignment, sales and HR teams, and activity tracking. Login shall require two-step verification.

### Dashboards and Analytics

The system shall report leads and sources, conversion, follow-up performance, call and email activity, quotations, won/lost deals and reasons, revenue, profitability, recruitment, employee performance, and overall business performance.

Reports and eligible list views shall support authorized downloads in CSV and Excel `.xlsx` formats, daily, monthly, and six-month date ranges, filtering, ascending and descending sorting, and export of the selected view. Exported data shall respect user permissions and be auditable.

### Finance

The system shall report sales revenue, expenses, quotation value versus actual sales, deal profitability, monthly profit/loss, and overall financial results.

### Basic Invoicing

#### Initial scope (basic)

- `INV-BR-001`: The system shall create an invoice from an approved quotation or manually.
- `INV-BR-002`: The system shall auto-generate an invoice number.
- `INV-BR-003`: The system shall store company and customer billing details on the invoice.
- `INV-BR-004`: The system shall support products or services with quantity and rate.
- `INV-BR-005`: The system shall calculate GST using CGST plus SGST or IGST.
- `INV-BR-006`: The system shall calculate totals and the final invoice amount.
- `INV-BR-007`: The system shall generate an invoice PDF.
- `INV-BR-008`: The system shall send invoices through email.
- `INV-BR-009`: The system shall support these invoice statuses: Draft, Sent, Paid, and Cancelled.
- `INV-BR-010`: The system shall mark an invoice as Paid by recording the payment date and payment reference.

#### Deferred (advanced)

The following capabilities are outside the initial invoicing scope and shall be handled in a later phase:

- Credit notes.
- Partial payments and the Partially Paid status.
- Outstanding balance tracking.
- Overdue status and automation.
- Discounts.
- Detailed invoice history and recurring invoices.

## 4. Scope Constraints

- Single company; no tenant administration or tenant isolation.
- Internal users only unless a future decision expands the audience.
- Two-step verification is mandatory.
- One approved active phase at a time.
- External API and webhook traffic must use the approved gateway and security controls.
- Advanced invoicing capabilities listed in the Deferred section are excluded from the initial scope.

## 5. Open Business Decisions

MVP priorities, personas, required fields, status values, transition rules, duplicate policy, assignment policy, financial definitions, GST jurisdiction, currency, retention, and success metrics must be approved before the relevant FRD is finalized.

## 6. Requirement ID Convention

Business requirements use IDs such as `LEAD-BR-001`, `COMM-BR-001`, `QUOTE-BR-001`, `HR-BR-001`, `USER-BR-001`, `DASH-BR-001`, `FIN-BR-001`, and `INV-BR-001`.
