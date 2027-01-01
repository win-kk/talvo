# Talvo — Development Guide

**Status:** Planning only. The repository has not yet been scaffolded as an application.

## Current state
This repository is being prepared for Talvo discovery and planning. Existing WKK Project Standard materials are retained as references. There are no approved application setup commands or production environment details yet.

## Before implementation
1. Read AGENTS.md, PRODUCT.md, and ARCHITECTURE.md.
2. Review docs/SECURITY_PRIVACY.md and relevant data/API specifications.
3. Confirm the stack and record consequential choices as ADRs.
4. Define local setup, environment variables, test strategy, CI, and deployment ownership.
5. Break the first milestone into small tasks with acceptance criteria.

## Engineering principles
- Prefer a modular monolith for the first release unless evidence requires otherwise.
- Use TypeScript and strict type checking if the proposed TypeScript stack is selected.
- Separate UI, domain logic, persistence, and external providers.
- Validate untrusted input at server boundaries.
- Keep authorization close to data access and test cross-user isolation.
- Use reviewed migrations for schema changes.
- Avoid premature microservices, blockchain, custom video infrastructure, and a dedicated graph database.

## Git workflow
Use short-lived branches for focused work; keep commits small and descriptive; open pull requests for review; describe purpose, scope, risks, and verification. Never commit secrets, private evidence, or production data. Require review for auth, RLS, migrations, payments, and retention changes. Protect the default branch and require CI checks once implementation begins.

## Quality gates
Candidate checks after stack selection: formatting, linting, type checking, unit tests, integration tests, end-to-end tests for the learner journey, production build, dependency/secret scanning, and accessibility checks. Exact commands must be documented once tooling exists; do not assume commands that are not configured.

## AI-assisted development
Agents read AGENTS.md first, declare scope, and avoid overlapping file ownership. Treat generated code and tool output as unverified until reviewed. Never send user evidence or secrets to unapproved AI services. Require human review for security, privacy, data, and production changes. Report checks honestly.

## Secrets and data
Use safe placeholders in .env.example after stack selection. Store real values in approved secret storage. Never put service-role keys or provider secrets in browser code. Test RLS and authorization with multiple identities. Keep evidence private, validate uploads, expire signed URLs, and test deletion/revocation.

## Deployment
No production deployment is currently authorised or configured. Before deployment, document environments, approvals, migrations/rollback, monitoring, backup/restore, and incident contacts.
