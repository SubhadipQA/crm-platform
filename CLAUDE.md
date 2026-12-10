# CLAUDE.md — Agent Entry Point

> Version: 0.1 (FIRST DRAFT) | Status: DRAFT | Owner: TPM
> Every AI agent MUST read this file fully before doing anything in this repo.

## 1. Project in one paragraph
An internal business operations platform for ONE company (not multi-tenant). It covers lead management, follow-ups and communication, quotations, basic invoicing (GST), finance (P&L), HR recruitment, user/role management, and dashboards.

## 2. Decisions made so far
- Single company, internal use. Do NOT add multi-tenant logic.
- Two-step verification is required for all login.
- Phase 1 decision: login uses email + password (first factor) plus an OTP sent to the user's email (second factor).
- Later providers (phase number OPEN): Microsoft sign-in and/or a third-party OTP provider.
- Invoicing starts BASIC. Advanced invoicing comes in a later phase.
- Development is phased. Phase status flow is defined in [docs/00-governance/PHASE-GATES.md](docs/00-governance/PHASE-GATES.md) and must be applied consistently.
- A later phase must not become `ACTIVE` until the current phase is `PUBLISHED`, then `PASSED`, with sign-off recorded.
- The technology stack baseline is `PROPOSED` in [docs/02-architecture/ADR-001-technology-stack.md](docs/02-architecture/ADR-001-technology-stack.md) and is pending TPM approval. Do not treat it as approved.

## 3. Modules (reference only; specs do not exist yet)
1. Lead Management
2. Follow-up and Communication
3. Sales and Quotation
4. HR and Recruitment
5. User and Role Management (including two-step verification)
6. Dashboard and Analytics
7. Finance and Profit/Loss
8. Invoice Management (basic first)

## 4. Rules for agents (apply from day one)
1. Do NOT write application code until the TPM says a phase is ACTIVE and its spec is approved.
2. Work on ONE module/phase at a time. Never start the next on your own.
3. If something is missing, unclear, or conflicting: STOP and ask the TPM. Do not guess or invent requirements.
4. Never commit secrets, API keys, or real customer data.
5. Never push directly to `main`. Use branches and pull requests only.
6. Do not edit docs marked FROZEN. Propose a change to the TPM instead.

## 5. Documentation status
Docs are being written step by step, one at a time, each reviewed before the next. The project entry point is [README.md](README.md), and the single documentation index is [docs/README.md](docs/README.md). Only documents listed in `docs/README.md` are valid.

## 6. Reading order
1. Read this file completely.
2. Read [README.md](README.md).
3. Read [docs/README.md](docs/README.md) for document status, phase state, reading order, and open decisions.
4. Read only the task-relevant documents linked by `docs/README.md`.
