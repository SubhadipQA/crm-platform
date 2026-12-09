# CRM Platform

Internal business operations platform for one company. The system covers lead management, follow-ups and communication, quotations, basic GST invoicing, finance, HR recruitment, user and role management, and dashboards.

## Agent Entry Path

1. Read [CLAUDE.md](CLAUDE.md) completely. It contains the mandatory project rules.
2. Read this file for the project entry point and operating boundary.
3. Read [the documentation index](docs/README.md). It is the single source of truth for available project documentation, document status, phase order, and open decisions.
4. Open only the documents relevant to the active task, following the reading order in `docs/README.md`.
5. Do not write application code until the relevant phase specification is approved and explicitly marked `ACTIVE`.

## Current Status

- Documentation is being established and remains `DRAFT` unless a document says otherwise.
- No implementation phase is approved or active.
- The technology stack baseline is documented as `PROPOSED` in [ADR-001](docs/02-architecture/ADR-001-technology-stack.md) and is pending TPM approval.
- The system is single-company and not multi-tenant.
- Production login requires two-step verification; the third-party integration is completed at the final cross-module release gate.
- Invoicing is basic in the initial scope.

## Documentation

All project documentation is under [`docs/`](docs/). Start with [docs/README.md](docs/README.md); do not infer requirements from filenames or create undocumented behavior.
