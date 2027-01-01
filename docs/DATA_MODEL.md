# Talvo — Conceptual Data Model

**Status:** Conceptual only. This is not a database schema or migration.

## Design principles
Use clear ownership, explicit visibility, versioned mission/rubric definitions, and provenance for every skill claim. Avoid duplicate or unnecessary evidence. Enforce access rules at the data layer and application boundary.

## Candidate entities
- User/Profile: identity reference, display profile, preferences, consent state.
- Skill: canonical name, description, category, status.
- SkillPrerequisite: directed relationship between skills.
- LearnerGoal: user goal, target skill, context, and status.
- SkillMapSnapshot: versioned map/recommendation shown to a learner.
- Mission: creator-owned learning experience and publication state.
- MissionVersion: immutable published outcomes, content, stages, and requirements.
- MissionStage: ordered activity or milestone.
- Rubric/RubricVersion: criteria, levels, weights if appropriate, and guidance.
- Submission: learner attempt against a specific mission version.
- EvidenceItem: file/link reference, type, visibility, provenance, and metadata.
- Evaluation: method, model/rule/reviewer reference, rubric version, criterion results, limitations, and status.
- PeerReview: reviewer, conflict state, structured feedback, and timestamps.
- PassportEntry: derived skill/evidence view with learner-controlled visibility.
- CreatorProfile: creator capabilities and transparent quality indicators.
- ModerationCase: reports, decisions, actions, and appeal status.
- AuditEvent: security-sensitive actions and permission changes.
- AIUsageRecord: provider/model, task category, cost metadata, and status.

## Relationships
A user can have many goals, submissions, evidence items, reviews, and Passport entries. A mission has multiple versions; a submission targets one version. A mission version references a rubric version. An evaluation references a submission, rubric version, and assessment method. A skill may have prerequisite/related-skill relationships. A Passport entry references evidence/evaluation records. Creator and reviewer profiles reference users but have separate capability metadata.

## Integrity requirements
Published mission/rubric versions should not be silently mutated. Preserve submission/evaluation provenance. Public Passport views must follow explicit visibility rules. Revoking evidence access must invalidate public access paths. Evaluation writes should be idempotent and auditable. Do not store private repository contents unless necessary and consented.

## Deferred concepts
Wallets, credits, payments, payouts, sponsorship budgets, collaboration splits, and employer integrations are deferred. If later approved, use an immutable transaction ledger and server-side atomic settlement; never trust frontend balance changes.

## Next step
Translate this conceptual model into a reviewed logical schema only after MVP scope, stack, authorization, retention, and evidence formats are approved.
