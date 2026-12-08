# Git, CI/CD, and Release Policy

Status: DRAFT  
Owner: TBD  
Version: 0.1  
Last reviewed: 2026-12-04

## Current Rules

- Work is performed on branches and merged through pull requests.
- Direct pushes to `main` are prohibited.
- Pull requests must identify the phase, requirements, tests, and documentation affected.
- Secrets, API keys, and real customer data must never be committed.

## To Be Defined

Branch naming, required reviewers, CI checks, merge strategy, environment promotion, release approval, migration handling, rollback, hotfixes, and deployment ownership require technical-owner approval.

## Environment Promotion

Each completed module must be tested in the approved environment, marked `PASSED`, published through the approved release process, and signed off before the next module begins. The exact order between staging, development, and production, and whether development is a production replica or production-like environment, remain open decisions and must be recorded before implementation.
