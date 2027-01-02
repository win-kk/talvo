# Talvo — Security and Privacy

**Status:** Requirements baseline; not a legal compliance claim. Target architecture uses Amplify Gen 3, PostgreSQL RLS, private S3, Lambda, SQS, and Bedrock as the initial AI candidate.

## Data categories
Potential data includes account identifiers, profile details, goals, skill records, mission activity, uploaded evidence, repository links, assessment results, peer feedback, moderation reports, and operational logs. Collect only what is needed.

## Privacy principles
- Explain what is collected, why, who can access it, and retention periods.
- Keep learner evidence private by default.
- Make Passport sharing opt-in, granular, previewable, and revocable.
- Obtain explicit consent before connecting repositories or sending evidence to Bedrock or another AI provider.
- Offer account/data deletion and document backup deletion limits.
- Avoid collecting sensitive personal data unless essential and justified.

## Threats and baseline controls
| Threat | Control |
|---|---|
| Cross-user database exposure | Explicit PostgreSQL grants, RLS, server-side authorization, and negative tests |
| Cross-user evidence exposure | Private S3 bucket, scoped short-lived presigned URLs, ownership checks |
| Public or leaked S3 objects | S3 Block Public Access, bucket policy review, no permanent public object URLs |
| Malicious upload | Size/type limits, validation, quarantine/scanning where feasible, isolated processing |
| Unsafe URL/SSRF | URL validation, safe fetch proxy, block private/internal ranges |
| Prompt injection | Treat evidence as untrusted; isolate tools and validate model output |
| Account takeover | Secure managed authentication, session controls, rate limits |
| Reviewer abuse/bias | Conflict declarations, reports, audit trail, appeal |
| Queue replay/duplicate work | Idempotency keys, bounded retries, DLQ, audit metadata |
| Data leakage through logs | Redaction, access controls, retention limits |
| AI provider exposure | Data minimisation, explicit consent, reviewed provider/model terms, no secrets |
| Fraudulent skill claims | Evidence provenance, transparent status, human review where needed |

## Access control
Define resource-level permissions for learner, creator, reviewer, moderator, and administrator. Role membership alone must not grant access to private evidence. Apply database RLS to every exposed table and server-side checks to every privileged operation. Test multiple identities and negative cases. Treat the Amplify backend URL and publishable key as public values; security depends on grants, RLS, and server-side controls, not secrecy of those values.

## Storage and processing
- S3 Block Public Access must remain enabled.
- Presigned URLs must be short-lived, object-scoped, and issued only after ownership/consent checks.
- SQS messages should contain identifiers only, not evidence bytes, secrets, or full user profiles.
- Lambda workers use dedicated least-privilege roles and bounded concurrency.
- Bedrock receives only the minimum necessary evidence after explicit user consent. Store model, prompt, rubric, and evidence provenance.
- Never execute submitted code on the application server.

## Retention and deletion
Specify retention for raw uploads, extracted content, AI prompts/outputs, review records, logs, queue dead-letter messages, and backups. Deletion should propagate to derived data where feasible. Explain records retained for safety, fraud, or legal reasons.

## Operational security
Use IAM roles, managed secrets, dependency scanning, secure headers, rate limits, audit logs, encrypted backups, restore testing, and incident response. Set AWS Budgets and billing alerts. Redact secrets and user evidence from CloudWatch. Review IAM permissions for deployment, web runtime, and queue workers separately.

## Launch checklist
- [ ] Data inventory and purpose documented.
- [ ] Privacy notice and consent reviewed.
- [ ] Public/private defaults tested.
- [ ] PostgreSQL RLS and server authorization tests pass.
- [ ] S3 bucket policy, Block Public Access, and signed URL tests pass.
- [ ] Queue retry, idempotency, and DLQ recovery tested.
- [ ] AI provider data terms and consent reviewed.
- [ ] Retention/deletion process tested, including backups and DLQ.
- [ ] Incident and vulnerability reporting process defined.
- [ ] Security review completed for auth, storage, and integrations.

Legal obligations depend on launch markets, data types, and providers; obtain qualified review before launch.
