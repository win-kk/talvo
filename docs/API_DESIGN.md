# Talvo — API Design

**Status:** Logical boundaries only. No concrete routes or payload contracts are approved.

## Principles
Authenticate and authorize every protected request. Validate inputs and outputs. Use stable identifiers and explicit ownership. Make retries safe through idempotency. Return actionable errors without leaking sensitive information. Keep provider APIs behind internal adapters.

## Candidate resource groups
Profiles and consent; skills, prerequisites, goals, and Skill Maps; missions, versions, stages, and rubrics; submissions and evidence metadata; evaluations, peer reviews, and appeals; Passport entries and share-link controls; creator profiles and moderation; AI evaluation jobs and usage status.

## Authorization concept
| Resource/action | Learner | Creator | Reviewer | Moderator |
|---|---|---|---|---|
| Own profile | Read/update | Read/update | Read/update | Limited support access |
| Mission draft | No | Own drafts | No | Moderation only |
| Published mission | Read | Read | Read | Moderate |
| Own submission | Read/create | If own learner account | If assigned | Restricted case access |
| Review assignment | No | If assigned | Assigned only | Resolve disputes |
| Passport visibility | Own entries | Own entries | No | Report-based access |

All access is subject to ownership and consent; role labels alone do not grant evidence access.

## Asynchronous evaluation
Submission creation should return a durable identifier and evaluation status. Processing can be queued and retried. Clients can query status or receive notification. Failed jobs must be visible and recoverable without duplicate evaluations.

## Uploads and external URLs
Use pre-authorized upload flows, strict size/type limits, private object storage, short-lived signed URLs, and server-side ownership checks. Validate URLs against SSRF and redirect abuse. Do not fetch arbitrary URLs from the server without safeguards.

## Versioning and errors
Published mission/rubric versions should be immutable. Define consistent machine-readable errors with safe messages and request identifiers. Do not expose stack traces, provider secrets, or internal storage paths.

## Open decisions
REST versus typed RPC, route naming, pagination, event delivery, webhook signing, rate limits, API versioning, and external integration contracts require an approved architecture decision.
