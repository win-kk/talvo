# Talvo — Development Guide

**Status:** Planning only. The target AWS architecture is selected; the application has not been scaffolded and no AWS resources are confirmed as created.

## Current state
This repository contains Talvo planning documents and retained WKK Project Standard references. The selected target is AWS Amplify Gen 3 with its managed PostgreSQL/auth/Data API backend, private S3 evidence storage, Lambda processing, SQS assessment jobs, Bedrock as the initial AI candidate, CloudWatch, and AWS Budgets.

## Before implementation
1. Read AGENTS.md, PRODUCT.md, ARCHITECTURE.md, and the relevant security/data/API specifications.
2. Verify AWS account access, chosen region, Amplify Gen 3 availability, Next.js compatibility, quotas, and pricing.
3. Confirm the initial learner segment, skill domain, evidence formats, assessment policy, and product readiness gate.
4. Define the SQL schema, migrations, table grants, RLS policies, and identity mapping.
5. Design private S3 upload/download authorisation, object naming, retention, deletion, and validation.
6. Define Lambda roles, SQS retry/visibility/DLQ settings, idempotency, concurrency limits, and failure recovery.
7. Evaluate Bedrock models on a consented test set for quality, multilingual support, latency, region, data terms, and cost.
8. Define local setup, preview/production environments, CI, secrets, backup/restore, monitoring, and budget alerts.
9. Break the first end-to-end milestone into small tasks with acceptance criteria.

## Engineering principles
- Prefer a modular monolith for the first release.
- Keep UI, domain logic, persistence, and external providers separate.
- Use Amplify Gen 3's managed backend capabilities before introducing independently managed services.
- Treat database migrations as reviewed, version-controlled changes.
- Validate all inputs at trusted server boundaries.
- Enforce authorization with explicit PostgreSQL RLS and server-side checks.
- Use idempotent operations for uploads, assessment jobs, and result writes.
- Avoid premature microservices, blockchain, custom video infrastructure, and dedicated graph databases.

## AWS and environment practices
- Keep development/preview and production data isolated.
- Use least-privilege IAM roles for deployment, web runtime, and workers; never use administrator credentials in application code.
- Keep third-party secrets in AWS Secrets Manager or another approved secret store; use IAM roles for AWS-native services where possible.
- Keep S3 buckets private and issue short-lived, narrowly scoped presigned URLs only after server-side authorisation.
- Configure SQS retries, a dead-letter queue, bounded worker concurrency, and idempotency.
- Redact personal data, evidence contents, access tokens, and secrets from logs.
- Set AWS Budgets and billing alerts before creating billable resources.
- Document resource ownership, region, quotas, backup retention, restore procedure, and deletion lifecycle.
- Review generated IAM permissions and infrastructure changes before deployment.

## Git workflow
Use short-lived branches for focused work; keep commits small and descriptive; open pull requests for review; describe purpose, scope, risks, and verification. Never commit secrets, private evidence, or production data. Require review for auth, IAM, database policies/migrations, storage policies, and retention changes. Protect the default branch and require CI checks once implementation begins.

## Quality gates
Candidate checks: formatting, linting, type checking, unit tests, integration tests, end-to-end tests for the learner journey, production build, dependency/secret scanning, and accessibility checks. Add RLS tests using multiple identities, S3 access-control tests, and queue retry/idempotency tests when those services are introduced. Exact commands must be documented once tooling exists.

## AI-assisted development
Agents read AGENTS.md first, declare scope, and avoid overlapping file ownership. Treat generated code and tool output as unverified until reviewed. Never send user evidence or secrets to unapproved AI services. Require human review for security, privacy, infrastructure, data, and production changes. Report checks honestly.

## Data and privacy
Test authorization with multiple identities and negative cases. Keep evidence private, validate uploads, expire signed URLs, and test deletion/revocation. Minimise evidence sent to Bedrock; do not send content without explicit consent. Define model/provider retention and data terms before production use.

## Deployment
No production deployment is currently authorised or configured. Before deployment, document branch-to-environment mapping, approvals, infrastructure changes, migrations/rollback, monitoring, backup/restore, cost controls, and incident contacts.
