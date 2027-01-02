# Talvo — API Design

**Status:** Logical boundaries only. No concrete routes or payload contracts are approved. The selected API foundation is the Amplify Gen 3 Data API, with trusted server-side functions for privileged operations.

## Principles
Authenticate and authorize every protected request. Validate inputs and outputs. Use stable identifiers and explicit ownership. Make retries safe through idempotency. Return actionable errors without leaking sensitive information. Keep provider APIs behind internal adapters.

## API boundaries
- **Amplify Data API:** ordinary application data access, generated from PostgreSQL tables and protected by explicit grants and RLS.
- **Next.js server-side code / Lambda:** privileged workflows, signed URL issuance, AI provider calls, moderation actions, and queue submission.
- **Amazon SQS:** internal asynchronous assessment transport; not exposed directly to browsers.
- **Amazon S3:** private object storage accessed only through server-authorised presigned URLs.

Do not introduce API Gateway for the MVP unless a separately addressable public API or webhook endpoint is required.

## Candidate resource groups
Profiles and consent; skills, prerequisites, goals, and Skill Maps; missions, versions, stages, and rubrics; submissions and evidence metadata; evaluations, peer reviews, and appeals; Passport entries and share-link controls; creator profiles and moderation; AI evaluation jobs and usage status.

## Authorization concept
| Resource/action | Learner | Creator | Reviewer | Moderator |
|---|---|---|---|---|
| Own profile | Read/update | Read/update | Read/update | Limited support access |
| Mission draft | No | Own drafts | No | Moderation only |
| Published mission | Read | Read | Read | Moderate |
| Own submission | Read/create | If own learner account | If own learner account | Restricted case access |
| Review assignment | No | If assigned | Assigned only | Resolve disputes |
| Passport visibility | Own entries | Own entries | No | Report-based access |

All access is subject to ownership and consent; role labels alone do not grant evidence access.

## Evidence upload flow
1. Client requests an upload for a submission/evidence record.
2. Trusted server code verifies identity, ownership, allowed type, and size.
3. Server returns a short-lived, object-specific S3 presigned upload URL.
4. Client uploads directly to the private bucket.
5. Server verifies object metadata and completion before marking evidence ready.
6. Downloads use a fresh authorisation check and short-lived presigned URL.

## Asynchronous evaluation flow
1. Persist submission and pending assessment status.
2. Enqueue a minimal message containing identifiers and an idempotency key in SQS.
3. Lambda worker loads authorised evidence and mission/rubric context.
4. Run deterministic checks first; invoke Bedrock through the AI gateway only when suitable and consented.
5. Validate model output against a strict schema and evidence references.
6. Persist evaluation provenance and status idempotently.
7. Retry transient errors; route exhausted messages to a DLQ and expose recoverable failure state.

Clients query assessment status through the authenticated application API. Queue endpoints and privileged worker operations are never public.

## Uploads and external URLs
Use private object storage, strict size/type limits, short-lived signed URLs, and server-side ownership checks. Validate external URLs against SSRF and redirect abuse. Do not fetch arbitrary URLs from the server without safeguards.

## Versioning and errors
Published mission/rubric versions should be immutable. Define consistent machine-readable errors with safe messages and request identifiers. Do not expose stack traces, provider secrets, or internal storage paths.

## Open decisions
Exact route names, SQL schema/grants, API pagination, event delivery, webhook signing, rate limits, API versioning, and external integration contracts require an approved implementation design.
