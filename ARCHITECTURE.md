# Talvo — Architecture

**Status:** Conceptual design only. No stack, schema, API contract, or deployment topology is approved.

## Goals
Deliver a narrow learning-to-evidence loop with low operational overhead; protect private evidence and connected-account permissions; make assessment explainable and reviewable; isolate AI providers and storage integrations; and support incremental growth without premature distributed systems.

## Logical components
- Web experience: onboarding, Skill Map, mission player, submission, review, Passport, Creator Studio.
- Identity and profiles: authentication, preferences, consent, account lifecycle.
- Skill domain: skills, prerequisites, goals, and evidence-linked skill states.
- Mission service: definitions, versions, stages, rubrics, and publication state.
- Submission/evidence service: metadata, access controls, signed upload/download flows, and link validation.
- Assessment orchestrator: deterministic checks, AI rubric assistance, human review, appeals, and audit trail.
- Passport service: shareable view of evidence-backed skill records and visibility controls.
- Creator/review service: creator permissions, review assignments, reviewer quality, and moderation.
- AI gateway: prompt/version management, model selection, structured outputs, safety checks, and usage limits.
- Operations: observability, rate limits, backups, and admin tools.

These are logical boundaries, not a mandate for separate services. A modular monolith is a reasonable MVP candidate.

## Main data flows
**Learning:** goal/profile input → skill map recommendation → mission selection → mission progress.

**Evidence and evaluation:** submission → authorization and validation → private evidence storage/reference → deterministic checks → optional AI evaluation → optional peer/expert review → learner-visible result and appeal path.

**Passport:** evidence records → visibility and consent checks → public share view with method, date, scope, and limitations.

**Creator publishing:** draft mission → rubric/accessibility checks → moderation → versioned publication.

## Candidate technology direction
A TypeScript web stack such as Next.js, managed Postgres/auth/storage such as Supabase, and serverless hosting such as Vercel may fit a small team. This is a candidate, not a decision. Validate team familiarity, RLS and authorization, storage and backups, background jobs, AI provider terms/cost, deployment limits, and exit paths.

A relational database can represent the initial skill graph using relationship tables. A dedicated graph database is not required for the MVP unless measured needs justify it.

## Security and privacy
Enforce authorization server-side; never trust client-supplied user IDs or balances. Apply least privilege and row-level access controls. Keep evidence private and use short-lived signed URLs. Treat URLs, files, repositories, prompts, and AI output as untrusted. Request only necessary GitHub scopes. Never execute submitted code on the main app server. Define audit, deletion, retention, backup, and incident processes before launch.

## Reliability
Define timeouts, retries, idempotency, rate limits, backups, restore objectives, alerting, and graceful degradation. AI provider failure must not lose submissions; evaluation should be retryable and status-visible.

## Unresolved decisions
Initial domain, stack, hosting, auth methods, evidence formats, AI provider, job orchestration, schema, API style, analytics, email, moderation, and Passport visibility defaults remain open.

## Architecture decision records
Create ADRs only after consequential decisions are made. Record context, options, decision, consequences, owner, and date under docs/adr/.
