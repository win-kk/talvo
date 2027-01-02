# Talvo — Architecture

**Status:** AWS Amplify selected as the cloud platform. Detailed service configuration, schema, API contracts, and deployment topology remain to be designed.

## Goals
Deliver a narrow learning-to-evidence loop with low operational overhead; protect private evidence and connected-account permissions; make assessment explainable and reviewable; isolate AI providers and storage integrations; and support incremental growth without premature distributed systems.

## Selected platform direction
AWS Amplify is the chosen cloud platform. For a new project, evaluate the current Amplify Gen 3 experience first; do not assume older Gen 2 setup instructions apply unchanged. AWS documentation currently describes an integrated path combining managed hosting, PostgreSQL, sign-in, and a data API, with infrastructure defined from repository files. Confirm availability, supported regions, pricing, limits, and maturity of each required capability in the team's AWS account before building on it.

- Web hosting and Git-based deployments: AWS Amplify.
- Application framework: Next.js + TypeScript remains the candidate.
- Backend: prefer Amplify-managed backend capabilities where they meet requirements; use AWS-native services through supported integrations when necessary.
- File evidence: choose a private object-storage approach with short-lived access and explicit sharing controls.
- Asynchronous evaluation: design a durable job/queue workflow; select the AWS service only after checking retry, idempotency, timeout, and cost requirements.
- AI: provider/model selection remains open; isolate it behind an application gateway.

Official references: [Amplify for Next.js](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html), [Amplify backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html).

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

These are logical boundaries, not a mandate for separate services. A modular monolith is the MVP preference.

## Main data flows
**Learning:** goal/profile input → skill map recommendation → mission selection → mission progress.

**Evidence and evaluation:** submission → authorization and validation → private evidence storage/reference → deterministic checks → optional AI evaluation → optional peer/expert review → learner-visible result and appeal path.

**Passport:** evidence records → visibility and consent checks → public share view with method, date, scope, and limitations.

**Creator publishing:** draft mission → rubric/accessibility checks → moderation → versioned publication.

## Data and access design
Use PostgreSQL/relational modelling for the initial skill graph unless measured requirements justify another store. Define ownership and row/resource-level authorization explicitly. Verify how Amplify's auth identity maps to database authorization and test cross-user access. Do not assume generated CRUD access rules are sufficient for private evidence or complex review workflows.

## Security and privacy
Enforce authorization server-side; never trust client-supplied user IDs or balances. Keep evidence private and use short-lived signed URLs. Treat URLs, files, repositories, prompts, and AI output as untrusted. Request only necessary GitHub scopes. Never execute submitted code on the main app server. Define audit, deletion, retention, backup, and incident processes before launch. Apply least-privilege IAM roles and separate development, staging, and production environments.

## Reliability
Define timeouts, retries, idempotency, rate limits, backups, restore objectives, alerting, and graceful degradation. AI provider failure must not lose submissions; evaluation should be durable, retryable, and status-visible.

## Unresolved decisions
Amplify Gen 3 account/region fit; exact auth options; PostgreSQL schema and migration workflow; evidence storage; async job/queue service; AI provider; API boundaries; analytics; email; moderation; backup/restore; cost budgets; and Passport visibility defaults remain to be confirmed.

## Architecture decision records
See docs/adr/0001-aws-amplify-platform.md. Create further ADRs only after consequential decisions are made. Record context, options, decision, consequences, owner, and date under docs/adr/.
