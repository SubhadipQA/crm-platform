# AI Agent Rules

Status: DRAFT  
Owner: TPM  
Version: 0.1  
Last reviewed: 2026-12-04

## Rules

- Read `CLAUDE.md` and the relevant approved documentation before acting.
- Do not invent missing requirements; record questions and stop at unresolved boundaries.
- Do not write application code until the TPM has approved the phase specification and marked the phase `ACTIVE`.
- Work on one phase at a time.
- Never expose or commit secrets, API keys, credentials, or real customer data.
- Preserve user changes and do not perform destructive repository operations without explicit approval.
- Use pull requests and required checks for changes.
- Report files changed, validation performed, unresolved risks, and test results.

## Approval Boundaries

AI agents may draft documentation, code, tests, and operational material only within the approved phase and repository rules. Human review remains required for product approval, security decisions, production access, and phase sign-off.

## To Be Defined

The TPM must approve the exact agent permissions, required reviewers, tool restrictions, and production-access policy.
