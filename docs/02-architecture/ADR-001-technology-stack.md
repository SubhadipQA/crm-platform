# ADR-001: Technology Stack

Status: PROPOSED  
Owner: TPM  
Version: 0.1  
Date: 2026-12-09

## Decision

The TPM has decided the following baseline for the proposed technology stack:

- **Backend:** Node.js with Express, implemented as a modular monolith. Each business area must have a distinct module with strict module boundaries. Microservices are out of scope.
- **Database:** PostgreSQL.
- **Frontend:** React.
- **Schema validation:** Validation must be applied on both the backend and frontend. The specific validation library remains an open decision below.

This ADR records the proposed architecture direction. It does not approve the technology stack for implementation. The pending choices below require TPM confirmation before Phase 1 can be approved.

## Context

The platform is an internal business operations system for one company, not a multi-tenant product. It will cover user and role management, authentication, audit logging, integrations, leads, communication, quotations, basic invoicing, finance, recruitment, and dashboards.

Delivery is phased, with one active phase at a time. Phase 1 includes User and Role Management and the Integration Gateway. Each phase must be specified, approved, built, tested, published to its approved environment, marked `PASSED`, and signed off before the next phase starts.

The system will be built mostly by AI agents and maintained by a small development team that is new to Node.js. The stack therefore needs clear conventions, strong validation, simple local development, explicit module ownership, and interfaces that AI agents can follow consistently. The architecture must support internal authenticated users, controlled third-party integrations, auditability, security-sensitive workflows, and later growth without requiring a premature distributed-systems design.

Relevant constraints and requirements are defined in the [Business Requirements Document](../01-product/BRD.md), [Integration Gateway Requirements](INTEGRATION-GATEWAY.md), [Security and Privacy Baseline](../03-cross-cutting/SECURITY-PRIVACY.md), and the [Phase Register](../README.md).

### What Is Stored Where

The system must keep storage responsibilities explicit and auditable.

- **Business data:** Stored in PostgreSQL tables owned by the relevant module (e.g., users/roles, leads, quotations, invoices, finance records, recruitment records).
- **Communication history:** Stored in the business tables (e.g., calls, emails, notes, follow-ups) owned by the relevant module, with audit events recorded as required.
- **Job records:** Stored in PostgreSQL within the selected job queue's schema (e.g., a dedicated job-queue schema). Job payloads must not bypass module authorization rules.
- **Files (CVs, invoice PDFs, uploads):** Stored in the selected file storage system, with metadata and access control references stored in PostgreSQL.

## Options Considered

### Decided Baseline

#### Node.js with Express as a modular monolith

**Recommendation:** Use the TPM-decided baseline.

A single deployable backend should contain separate modules for each business area. Modules must expose deliberate interfaces and must not reach into another module's internal data or implementation. Shared infrastructure such as authentication, authorization, validation, audit logging, error handling, configuration, and integration gateway behavior should be centralized without turning business rules into an unowned shared layer.

**Alternative:** Microservices.

**Trade-offs:** A modular monolith reduces deployment, local-environment, operational, and debugging complexity for a small team. It also makes phase-by-phase delivery easier while preserving boundaries in code. Microservices could provide independent scaling and deployment later, but would add network contracts, service discovery, distributed tracing, data ownership, deployment, and failure-handling overhead before the product needs it. Microservices are therefore out of scope for this decision.

#### PostgreSQL

**Recommendation:** Use the TPM-decided database baseline.

PostgreSQL provides relational integrity for users, roles, permissions, audit events, leads, quotations, invoices, finance records, and reporting relationships. It is also suitable for a modular monolith where transactional workflows cross related records but remain within one database boundary.

**Alternative:** A document database or another relational database.

**Trade-offs:** A document database could simplify some variable-shaped records but would make relational integrity, reporting, and financial consistency less direct. Another relational database could also satisfy the requirements, but changing from the TPM-decided PostgreSQL baseline would require a separate decision and comparison.

#### React

**Recommendation:** Use the TPM-decided frontend baseline.

React is suitable for authenticated internal workflows, role-aware navigation, forms, tables, dashboards, and module-specific user interfaces. Frontend module boundaries should mirror backend business areas where practical.

**Alternative:** Another frontend framework or server-rendered frontend.

**Trade-offs:** Another framework could provide different rendering or convention benefits, but would introduce a new choice outside the TPM decision. React supports the required internal application workflows; the application delivery mode remains an open decision below.

### Open Decisions Pending TPM Confirmation

Each item below is intentionally unresolved. The recommendation is not an approval.

#### TypeScript vs plain JavaScript

**Status:** CONFIRMED (TPM).

**Recommendation:** TypeScript (required).

**Alternatives:** Plain JavaScript.

**Trade-offs:** TypeScript adds compile-time type checking, explicit contracts, safer refactoring, and better assistance for AI agents and a team new to Node.js. It adds configuration, build, and type-definition maintenance. Plain JavaScript reduces initial setup and avoids a compilation step, but shifts more defects to runtime and makes contracts between modules and validation boundaries less visible.

#### Zod vs Joi for schema validation

**Status:** CONFIRMED (TPM).

**Recommendation:** Zod on both frontend and backend.

**Alternatives:** Joi, or another library proposed in a later decision.

**Trade-offs:** Zod can provide schemas that are closely aligned with TypeScript types and can be shared across frontend and backend packages. Joi is a mature validation option with a different API and ecosystem. The final choice must consider shared-schema packaging, error formatting, coercion behavior, performance needs, and how validation errors are presented to users and APIs.

#### React with Vite (SPA) vs Next.js

**Status:** CONFIRMED (TPM).

**Recommendation:** React with Vite (SPA), not Next.js.

**Alternatives:** Next.js.

**Trade-offs:** A Vite SPA is a smaller deployment model for an authenticated internal application and avoids introducing server-side rendering and framework routing concerns that may not provide value here. Next.js offers integrated routing, server rendering, and full-stack conventions, which could help if public pages, SEO, or server-rendered workflows become requirements. The choice must account for authentication, deployment, routing, testing, asset handling, and future public access needs.

#### Database access layer and migrations: Prisma vs Drizzle

**Status:** OPEN.

**Recommendation:** OPEN; compare Drizzle and Prisma against the module-boundary, migration, transaction, reporting, and AI-agent-maintainability requirements before Phase 1 approval.

**Alternatives:** Drizzle or Prisma.

**Trade-offs:** Prisma may provide a higher-level generated client and clear schema workflow, while Drizzle may provide more direct SQL-like control and a lighter abstraction. The decision must evaluate migration review and rollback behavior, transaction support, PostgreSQL feature access, generated types, query transparency, reporting queries, seed data, test isolation, and enforcement of module data ownership. Migrations must be tracked in Git.

#### Background jobs and scheduled reminders: pg-boss vs BullMQ with Redis vs Graphile Worker

**Status:** OPEN.

**Recommendation:** Open; prefer the option that keeps early operations simple and uses the selected PostgreSQL and hosting model without introducing an unnecessary second infrastructure dependency.

**Alternatives:** pg-boss, BullMQ with Redis, or Graphile Worker.

**Trade-offs:** pg-boss uses PostgreSQL as the job store, which may reduce infrastructure for an early internal system. BullMQ is commonly paired with Redis and may offer a strong queueing model for higher-throughput or more independent job workloads, but it introduces a second datastore dependency. Graphile Worker also uses PostgreSQL, but requires alignment with the chosen schema, connection management, migration approach, and operational model. The decision must cover retries, idempotency, delayed jobs, recurring reminders, failure inspection, concurrency, observability, recovery, operational ownership, and whether an additional datastore is acceptable.

#### Managed PostgreSQL provider and region

**Status:** OPEN.

**Recommendation:** OPEN; decide provider and region only after data location requirements, backup expectations, and operational ownership are defined.

**Alternatives:** AWS RDS, Google Cloud SQL, Neon, Supabase, or another managed PostgreSQL provider.

**Trade-offs:** Providers vary in operational burden, regional availability, connectivity, observability, maintenance windows, and backup and point-in-time recovery capabilities. The decision must define data location requirements, backup frequency and retention, point-in-time recovery needs, and how the job queue connects (including whether the job runner uses a direct database connection). The application must use standard PostgreSQL features to avoid provider lock-in and must not rely on provider-specific authentication features.

#### File storage for CVs, invoice PDFs, and uploads

**Status:** OPEN.

**Recommendation:** OPEN; store files in a dedicated storage system with file metadata and access control references stored in PostgreSQL.

**Alternatives:** Object storage or server disk.

**Trade-offs:** Object storage can provide durability, scalable retrieval, and controlled access patterns, but requires integration and careful access control. Server disk can simplify early development but complicates scaling, backups, retention, and multi-instance hosting. The decision must align with the security and privacy baseline for controlled access to CVs and invoices, retention rules, audit events for access where required, and environment separation.

#### Two-step verification approach

**Status:** PARTIALLY CONFIRMED (TPM).

**Recommendation:** Phase 1 uses password + email OTP as the two-step verification method.

**Alternatives:** Later phase providers: Microsoft sign-in and/or a third-party OTP provider (phase number is OPEN).

**Trade-offs:** Email OTP avoids introducing a separate two-step verification provider dependency in Phase 1, but depends on email deliverability, introduces OTP resend/rate-limit concerns, and requires careful audit and lockout controls. Later SSO/OTP providers can improve user experience and security posture, but add integration and operational complexity and must be planned as a separate phase.

**TPM decisions required:**

- Which phase number should later providers (Microsoft sign-in and/or third-party OTP provider) belong to?

#### Phase 1 Email OTP (Second Factor) Rules

Status: DRAFT TPM decision record (values below are proposed and require TPM confirmation).

Proposed rules (to confirm):

- OTP expiry: 10 minutes.
- One-time use: OTP invalidated immediately after successful verification.
- Max wrong attempts per OTP: 5.
- Resend limit: 3 resends per 15 minutes per user.
- Storage: store a hashed OTP value (never store plaintext OTP), with a per-OTP salt, plus expiry timestamp.
- Audit events: OTP requested, OTP sent (success/failure), OTP verified (success/failure), OTP expired, account temporarily locked due to OTP failures.

TPM confirmation required: confirm or edit the values above.

#### Phase 1 Email OTP Sending (Free Email Service)

Status: OPEN (TPM decision required).

Options (do not select yet):

- **Gmail SMTP (personal mailbox):** easy setup, but may have strict sending limits and throttling, can trigger anti-abuse protections, and may not be acceptable for automated OTP delivery under policy.
- **Outlook/Office mailbox SMTP:** similar simplicity, but can have throttling, deliverability variability, and policy/operational risk for automated OTP delivery.
- **Free-tier transactional email provider (e.g., SendGrid):** typically better deliverability and basic delivery telemetry, but free tiers can be limited or change without notice and introduce provider keys/secrets and operational ownership.

Non-production-only option:

- **SMTP capture tool for dev/test:** safe for local and test environments, but not acceptable for real OTP delivery.

TPM decision required: pick one Phase 1 option, and confirm whether Phase 1 must support production-like delivery testing in staging.

#### PDF generation

**Status:** OPEN.

**Recommendation:** Open; select a library or service after invoice layout, deployment, font embedding (must support the rupee sign `₹`), security, and operational requirements are defined.

**Alternatives:** A Node.js PDF library, HTML-to-PDF rendering, or an approved external PDF service through the Integration Gateway.

**Trade-offs:** In-process generation can simplify data control and reduce an external dependency, but may add runtime and font-rendering complexity. HTML-to-PDF can make invoice layouts easier to maintain but may require a browser runtime. An external service may provide consistent rendering but introduces provider dependency, data-transfer, availability, cost, and secret-management concerns. No library, service, provider, or price is selected.

#### Excel and CSV libraries

**Status:** OPEN.

**Recommendation:** Open; select libraries that preserve permission filtering, stable column definitions, safe escaping, date/time semantics, and acceptable memory behavior for approved export limits.

**Alternatives:** Separate Node.js libraries for CSV and Excel, a single library supporting both, or a controlled export service through the Integration Gateway.

**Trade-offs:** A library can keep exports inside the application and make authorization easy to enforce before generation. Different libraries vary in streaming support, formula-injection protections, formatting, large-file behavior, `.xlsx` compatibility, and whether generated files embed fonts that render the rupee sign `₹` correctly in downstream consumption. An external service could handle large exports but adds integration and data-protection concerns. The decision must align with the reporting/export requirements and must not bypass audit or permission checks.

#### Email provider

**Status:** OPEN.

**Recommendation:** OPEN; use an approved email provider through the Integration Gateway after provider, delivery, and operational requirements are decided.

**Alternatives:** SMTP or a transactional email service.

**Trade-offs:** SMTP may fit existing organizational infrastructure but can require more operational ownership. A transactional API may improve delivery tracking, templates, retries, and provider observability but introduces external dependency, credential, privacy, and availability considerations. The decision must define sender identity, templates, attachments, retries, bounce handling, audit events, rate limits, delivery status, and secret management. No provider is selected.

#### Testing tools

**Status:** OPEN.

**Recommendation:** Open; use one coherent toolchain covering unit tests, API/integration tests, and browser end-to-end tests, with the final tools selected before Phase 1 approval.

**Alternatives:** Node.js-native unit and API tooling plus a browser automation tool, or another toolchain proposed by the technical owner.

**Trade-offs:** A small consistent toolchain reduces setup and maintenance for a new team and makes AI-generated tests easier to review. Specialized tools may provide stronger fixtures, browser coverage, API assertions, or reporting but increase dependencies and conventions. The decision must specify unit, API/integration, permission/security, contract, migration, end-to-end, and regression coverage, along with CI execution, test data isolation, environment requirements, evidence retention, and ownership.

#### Hosting and environments

**Status:** OPEN.

**Recommendation:** Open; choose hosting and environment arrangements only after operational ownership, data protection, deployment, backups, observability, access control, and environment-promotion requirements are defined.

**Alternatives:** A managed application platform, managed virtual machines or containers, or another hosting model approved by the TPM. The specific provider and service are not selected.

**Trade-offs:** A managed platform can reduce infrastructure administration and support faster delivery. Virtual machines or containers can provide more control over networking, runtime, and deployment but require more operational work. The final choice must define development, test, staging or production-like development, and production environments; database hosting; secret management; backup and recovery; logs and monitoring; deployment and rollback; network boundaries; data residency; access controls; and the exact promotion order. No provider, region, price, or environment topology is assumed.

## Consequences

### Benefits

- A modular monolith gives the team one deployable system while preserving business-area boundaries for phased delivery.
- PostgreSQL supports transactional workflows, relational integrity, audit history, and reporting across the CRM, finance, invoice, and user domains.
- React supports authenticated internal screens, forms, tables, dashboards, and module-specific workflows.
- Backend and frontend validation can reject malformed data at both boundaries and make contracts explicit.
- The proposed approach limits early infrastructure and distributed-systems overhead, which is appropriate for a single-company internal platform and a small team new to Node.js.
- The architecture can evolve later if a real scaling or ownership need justifies extracting a bounded module or integration.

### Costs and Constraints

- Strict module boundaries require discipline in code structure, database access, API design, review, and testing.
- A modular monolith will share a deployment and may share runtime failure impact across modules.
- PostgreSQL becomes a central operational dependency and requires backup, recovery, migration, access-control, and performance practices.
- The team must learn Node.js, Express, React, the selected type and validation conventions, and the selected data-access and testing tools.
- Shared schemas and cross-module contracts must be versioned and reviewed so AI-generated changes do not silently couple modules.
- The unresolved choices block a complete implementation standard until the TPM confirms them.

### Risks

- **Boundary erosion:** Direct access to another module's internals or tables could create hidden coupling. Mitigation: define module ownership, public interfaces, review rules, and boundary tests before implementation.
- **AI-generated inconsistency:** Different agents could introduce competing patterns. Mitigation: confirm the toolchain, establish examples and conventions, require focused reviews, and keep architecture decisions traceable.
- **Security gaps in authentication and two-step verification:** Misconfigured login/OTP rules or missing test evidence could allow weak access controls. Mitigation: isolate environments, require Phase 1 login + email OTP tests, audit authentication events, and keep production release blocked until sign-off.
- **Migration or data-integrity errors:** Schema changes could damage financial, audit, or identity data. Mitigation: review migrations, test rollback and recovery, use transactions, and retain evidence for each phase.
- **Operational overload:** Jobs, PDF generation, exports, email, and integrations may add hidden infrastructure. Mitigation: decide providers and operational ownership before implementing each capability, and prefer the simplest viable option for the current phase.
- **Monolith bottlenecks:** A single deployment could become difficult to scale or release. Mitigation: preserve boundaries, monitor module-level behavior, and revisit extraction only with evidence and a separate ADR.
- **Unclear environment promotion:** Inconsistent development, test, and production-like environments could invalidate test results. Mitigation: document the environment sequence, access controls, data rules, and release evidence before Phase 1 approval.

### Phase-by-Phase Delivery and Module Boundaries

The proposed stack supports the TPM-decided phase order as follows:

1. **Phase 1: Foundation and Integration Gateway.** Establish the Express application shell, module boundary conventions, PostgreSQL access and migration approach, React application shell, shared validation boundary, authentication and authorization foundations, audit logging, and gateway controls. Do not implement later business modules in this phase.
2. **Phase 2: Lead Management.** Add the lead module through its approved interfaces. It may consume identity, authorization, audit, and gateway capabilities from Phase 1, but must keep lead rules and data ownership within its module.
3. **Phase 3: Follow-up and Communication.** Add communication and follow-up workflows using approved gateway and identity interfaces. Provider-specific behavior remains behind the gateway.
4. **Phase 4: Sales and Quotation.** Add quotation workflows and reference approved lead and communication contracts rather than reaching into their internals.
5. **Phase 5: Basic Invoice Management.** Add basic invoice creation, GST calculations, PDF generation, email delivery, and payment status according to approved contracts. Advanced invoicing remains deferred.
6. **Phase 6: Finance and Profit/Loss.** Add financial reporting and definitions using approved invoice and sales interfaces and consistent PostgreSQL transaction and reporting rules.
7. **Phase 7: HR and Recruitment.** Add recruitment workflows with access controls and privacy boundaries appropriate for candidate data.
8. **Phase 8: Dashboard and Analytics.** Add cross-module reporting through approved read models, queries, or contracts without bypassing module authorization or audit requirements.
9. **Phase 9: Advanced Invoicing.** This phase is deferred and outside the initial scope. It must not be implemented by assumption.

Each phase must remain independently specified, tested, published, and signed off. Shared platform capabilities may be extended only through reviewed interfaces that preserve module ownership and the one-active-phase rule.

### What Must Be Decided Before Phase 1 Can Be Approved

- Confirm this ADR's proposed baseline and confirm that the modular monolith is the intended architecture.
- Confirm TypeScript or plain JavaScript.
- Confirm Zod or Joi and the shared-schema strategy across frontend and backend.
- Confirm React with Vite or Next.js and the frontend delivery model.
- Confirm Prisma or Drizzle, migration ownership, transaction conventions, and module data-access boundaries.
- Confirm pg-boss, BullMQ with Redis, or Graphile Worker, including retry, scheduling, failure handling, and operational ownership.
- Confirm the managed PostgreSQL provider and region, data location requirements, backup and point-in-time recovery requirements, and connectivity model (including job runner connectivity).
- Confirm file storage (object storage vs server disk), metadata ownership in PostgreSQL, access control, and retention approach for CVs, invoice PDFs, and uploads.
- Confirm the two-step verification method for Phase 1 (password + email OTP) and confirm later provider phase number and approach.
- Confirm PDF generation, Excel/CSV, and email tools or providers, including gateway boundaries and failure handling.
- Confirm unit, API/integration, and browser end-to-end testing tools and required evidence.
- Confirm hosting, environment topology, access controls, deployment, rollback, backup, recovery, monitoring, data protection, and promotion order without assuming a provider.
- Confirm the Phase 1 specification, dependencies, acceptance criteria, test scenarios, and sign-off responsibilities.
- Confirm the module boundary rules, shared infrastructure ownership, API and schema versioning rules, and PostgreSQL migration review process.

### TPM Questions (OPEN)

The decisions below are still required. This section lists a recommendation and the key trade-off, but does not choose on the TPM's behalf.

- **Database access layer: Prisma vs Drizzle.** Recommendation: prefer the option that makes module boundaries and migration review easiest for a small team and AI-assisted development. Trade-off: Prisma can be higher-level and convention-driven; Drizzle can be closer to SQL and more explicit.
- **Job queue: pg-boss vs BullMQ (Redis) vs Graphile Worker.** Recommendation: prefer a PostgreSQL-backed option unless Redis is already an accepted dependency. Trade-off: Redis queues can be strong but add infrastructure; Postgres-backed queues reduce infrastructure but require careful DB load planning.
- **Hosting and environments.** Recommendation: choose the simplest hosting model that still supports environment separation, secrets, auditability, rollback, and backups. Trade-off: managed platforms reduce ops work but can constrain networking/runtime control.
- **Managed PostgreSQL provider + region.** Recommendation: choose a provider/region that satisfies data location requirements and supports backups + point-in-time recovery. Trade-off: providers differ in operational control, connectivity, and maturity; avoid provider lock-in by using standard Postgres features.
- **File storage: object storage vs server disk.** Recommendation: object storage for durability and environment separation. Trade-off: server disk can be simpler early but complicates scaling, backups, and multi-instance hosting.
- **Testing tools (unit/API/E2E).** Recommendation: pick one coherent toolchain that the team can run locally and in CI with stable fixtures. Trade-off: specialized tools can be stronger but increase conventions and maintenance.
- **PDF, Excel/CSV, and email tools/providers.** Recommendation: pick tools that meet audit, permission, and rupee-font requirements with predictable operational behavior. Trade-off: in-process libraries reduce dependencies but can increase runtime complexity; external services add provider risk and secret management.

Owners the TPM must name (OPEN):

- Integration Gateway owner.
- Security owner.
- Production operations owner.
- Support owner.

## Status and Approval

- Status: Proposed
- Decision owner: TPM
- Approver: Pending TPM confirmation
- Related documents: [Business Requirements Document](../01-product/BRD.md), [Integration Gateway Requirements](INTEGRATION-GATEWAY.md), [Security and Privacy Baseline](../03-cross-cutting/SECURITY-PRIVACY.md), [Documentation Index](../README.md)
- Supersedes: None
