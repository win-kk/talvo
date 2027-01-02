# Talvo — Tasks and Project Status

**Overall status:** Discovery and architecture planning. The target AWS architecture is selected. Application implementation and AWS resource creation are not yet authorised.

## Planning completed
- [x] Confirm repository and default branch.
- [x] Preserve WKK Project Standard reference materials.
- [x] Establish working product positioning and hypothesis.
- [x] Define provisional MVP boundaries and major risks.
- [x] Draft conceptual product, data, API, AI, and security specifications.
- [x] Select AWS Amplify as the cloud platform.
- [x] Select AWS Amplify Gen 3 as the target platform generation, subject to account/region validation.
- [x] Select the MVP target architecture: Amplify-managed PostgreSQL/auth/Data API, private S3, Lambda, SQS/DLQ, Bedrock candidate, CloudWatch, and AWS Budgets.
- [x] Record platform and architecture decisions in ADRs.

## Discovery — next
- [ ] Select one initial learner segment and one skill domain.
- [ ] Interview prospective learners, creators, and reviewers; record actual findings.
- [ ] Map current alternatives and validate differentiation with evidence.
- [ ] Test willingness to complete missions and share evidence.
- [ ] Define pilot success measures and baselines.
- [ ] Test whether a Skill Passport solves a real user need.

## Product decisions
- [ ] Confirm smallest end-to-end MVP.
- [ ] Confirm evidence formats and initial mission types.
- [ ] Define assessment states, appeals, and human review availability.
- [ ] Decide initial language and accessibility requirements.
- [ ] Define public/private defaults and account deletion expectations.

## AWS technical readiness
- [ ] Confirm AWS account, billing owner, chosen region, and Amplify Gen 3 service availability.
- [ ] Confirm supported Next.js version/adapter and deployment workflow.
- [ ] Confirm Amplify plan, account-level allowances, backend capacity, and expected monthly cost.
- [ ] Design PostgreSQL schema, migrations, grants, RLS, and identity mapping.
- [ ] Design private S3 bucket policy, presigned uploads/downloads, validation, retention, and deletion.
- [ ] Design Lambda roles and secure server-side entry points.
- [ ] Define SQS retry, visibility timeout, DLQ, idempotency, and concurrency settings.
- [ ] Evaluate Bedrock models for region availability, quality, multilingual performance, privacy terms, latency, and cost.
- [ ] Define CloudWatch dashboards/alarms, log redaction, AWS Budgets, and billing alerts.
- [ ] Define backup/restore and recovery objectives.
- [ ] Review threat model and authorization tests.

## First implementation milestone — not yet authorised
- [ ] Scaffold Next.js + TypeScript and connect Amplify Gen 3.
- [ ] Implement authentication and least-privilege data access.
- [ ] Build one learner journey from goal to mission to evidence submission.
- [ ] Add private evidence upload to S3.
- [ ] Add queued assessment through SQS and Lambda with deterministic checks first.
- [ ] Integrate a Bedrock model only after model evaluation and explicit approval.
- [ ] Show evidence and assessment method in a basic Skill Passport.
- [ ] Verify RLS, S3 privacy, queue idempotency, and cross-user access boundaries.
- [ ] Run automated checks and end-to-end tests.

## Blockers
- No validated initial learner segment/domain.
- AWS account, region, quotas, plan, and actual cost envelope have not been verified.
- No final schema, RLS policies, S3 policies, or queue configuration.
- No Bedrock model has been selected or quality-tested.
- No creator/reviewer supply model.
- No approved payments or creator payout design.

Move tasks into implementation only after the readiness gate in PRODUCT.md is met. Do not mark research, tests, integrations, or deployments complete without evidence.
