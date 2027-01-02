# Talvo — Development Guide

**Status:** Planning only. AWS Amplify is the selected cloud platform; the application has not yet been scaffolded.

## Current state
This repository is being prepared for Talvo discovery and planning. Existing WKK Project Standard materials are retained as references. No AWS resources, application environment, or production deployment are confirmed.

## Before implementation
1. Read AGENTS.md, PRODUCT.md, and ARCHITECTURE.md.
2. Review docs/SECURITY_PRIVACY.md and relevant data/API specifications.
3. Use the current AWS Amplify documentation and verify the chosen Amplify generation, account, region, service availability, quotas, and pricing.
4. Confirm the Next.js version and supported Amplify adapter/build path.
5. Define local setup, sandbox strategy, environment variables, test strategy, CI, IAM permissions, and deployment ownership.
6. Break the first milestone into small tasks with acceptance criteria.

## Engineering principles
- Prefer a modular monolith for the first release unless evidence requires otherwise.
- Use Next.js and TypeScript if retained after the compatibility check.
- Keep infrastructure definitions version-controlled and reviewable.
- Separate UI, domain logic, persistence, and external providers.
- Validate untrusted input at server boundaries.
- Keep authorization close to data access and test cross-user isolation.
- Use reviewed database migrations and a documented rollback strategy.
- Avoid premature microservices, blockchain, custom video infrastructure, and a dedicated graph database.

## AWS and environment practices
- Use separate isolated development, staging, and production environments.
- Apply least-privilege IAM roles; do not use administrator credentials in app runtime.
- Keep secrets in AWS-managed secret/configuration facilities, never in Git or browser bundles.
- Review generated IAM permissions and infrastructure changes before deployment.
- Set billing alerts/budgets and resource cleanup rules for developer sandboxes.
- Document backup, restore, region, logging, and incident procedures.
- Never expose database credentials, privileged keys, or service-role secrets to client code.

## Git workflow
Use short-lived branches for focused work; keep commits small and descriptive; open pull requests for review; describe purpose, scope, risks, and verification. Never commit secrets, private evidence, or production data. Require review for auth, IAM, database policies/migrations, payments, and retention changes. Protect the default branch and require CI checks once implementation begins.

## Quality gates
Candidate checks after stack selection: formatting, linting, type checking, unit tests, integration tests, end-to-end tests for the learner journey, production build, dependency/secret scanning, and accessibility checks. Add infrastructure policy checks and authorization tests when AWS resources are introduced. Exact commands must be documented once tooling exists.

## AI-assisted development
Agents read AGENTS.md first, declare scope, and avoid overlapping file ownership. Treat generated code and tool output as unverified until reviewed. Never send user evidence or secrets to unapproved AI services. Require human review for security, privacy, infrastructure, data, and production changes. Report checks honestly.

## Data and privacy
Test authorization with multiple identities and negative cases. Keep evidence private, validate uploads, expire signed URLs, and test deletion/revocation. Minimise personal data sent to AI providers and document retention.

## Deployment
No production deployment is currently authorised or configured. Before deployment, document branch-to-environment mapping, approvals, infrastructure changes, migrations/rollback, monitoring, backup/restore, cost controls, and incident contacts.
