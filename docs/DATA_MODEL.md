# Talvo — Conceptual Data Model

**Status:** Conceptual only. This is not a database schema or migration. The selected persistence target is Amplify-managed PostgreSQL.

## Design principles
Use clear ownership, explicit visibility, versioned mission/rubric definitions, and provenance for every skill claim. Avoid duplicate or unnecessary evidence. Enforce access rules with PostgreSQL row-level security (RLS) and trusted server-side checks.

## Candidate entities
- User/Profile: auth identity reference, display profile, preferences, consent state.
- Skill: canonical name, description, category, status.
- SkillPrerequisite: directed relationship between skills.
- LearnerGoal: user goal, target skill, context, and status.
- SkillMapSnapshot: versioned map/recommendation shown to a learner.
- Mission: creator-owned learning experience and publication state.
- MissionVersion: immutable published outcomes, content, stages, and requirements.
- MissionStage: ordered activity or milestone.
- Rubric/RubricVersion: criteria, levels, weights if appropriate, and guidance.
- Submission: learner attempt against a specific mission version.
- EvidenceItem: S3 object key or external link, type, visibility, provenance, and metadata.
- Evaluation: method, model/rule/reviewer reference, rubric version, criterion results, limitations, and status.
- AssessmentJob: queue correlation/idempotency key, status, attempts, timestamps, and failure metadata.
- PeerReview: reviewer, conflict state, structured feedback, and timestamps.
- PassportEntry: derived skill/evidence view with learner-controlled visibility.
- CreatorProfile: creator capabilities and transparent quality indicators.
- ModerationCase: reports, decisions, actions, and appeal status.
- AuditEvent: security-sensitive actions and permission changes.
- AIUsageRecord: provider/model, task category, token/cost metadata, and status.

## Relationships
A user can have many goals, submissions, evidence items, reviews, and Passport entries. A mission has multiple versions; a submission targets one version. A mission version references a rubric version. An evaluation references a submission, rubric version, and assessment method. A skill may have prerequisite/related-skill relationships. A Passport entry references evidence/evaluation records. AssessmentJob records correspond to one submission attempt or evaluation version. Creator and reviewer profiles reference users but have separate capability metadata.

## Persistence and storage boundaries
- PostgreSQL stores application records, metadata, relationships, state, and audit provenance.
- S3 stores private evidence bytes. PostgreSQL stores object keys and metadata, never permanent public URLs.
- Queue messages contain identifiers and minimal metadata only; do not place file contents, secrets, or full personal profiles in SQS.
- AI provider outputs are stored only after schema validation and provenance capture.

## Integrity requirements
Published mission/rubric versions should not be silently mutated. Preserve submission/evaluation provenance. Public Passport views must follow explicit visibility rules. Revoking evidence access must invalidate public access paths. Evaluation writes should be idempotent and auditable. Do not store private repository contents unless necessary and consented.

## Deferred concepts
Wallets, credits, payments, payouts, sponsorship budgets, collaboration splits, and employer integrations are deferred. If later approved, use an immutable transaction ledger and server-side atomic settlement; never trust frontend balance changes.

## Next step
Translate this conceptual model into reviewed PostgreSQL migrations, indexes, constraints, grants, and RLS policies only after MVP scope, authorization, retention, and evidence formats are approved.
