# Talvo — Architecture

**Status:** Selected target architecture for the MVP. No application code or AWS resources have been created. Account, region, quotas, and current service availability must be verified before deployment.

## Architecture goals
Deliver the learner journey with low operational overhead; protect private evidence and connected-account permissions; make assessment explainable and reviewable; isolate AI providers and storage integrations; and scale incrementally without premature distributed systems.

## Selected architecture

### Application and delivery
- **Framework:** Next.js + TypeScript.
- **Platform:** AWS Amplify Gen 3 for Git-connected builds, hosting, deployment previews, and environment management.
- **Environments:** local development, preview/staging, and production with separate backend data. Never use production data for development.
- **Application shape:** modular monolith with explicit domain modules. Do not split into microservices for the MVP.

### Core backend
Use the integrated Amplify Gen 3 backend for:
- Managed PostgreSQL database.
- Managed sign-in, authentication, and user management.
- Generated, PostgREST-compatible Data API and client SDK.
- Repository-defined SQL migrations, access grants, and row-level security (RLS).

Use PostgreSQL as the system of record for profiles, skills, prerequisites, goals, missions, mission/rubric versions, submissions, evidence metadata, evaluations, peer reviews, Passport entries, moderation, and audit records. The initial Skill Map is a relational graph represented by skill and prerequisite tables; do not introduce a graph database.

**Authorization rule:** every table and operation must have reviewed grants and RLS policies. Browser requests use the Data API as the visitor or signed-in user. Privileged operations run only on trusted server-side code with least-privilege IAM. Never rely on a publishable key or client-supplied user ID as an authorization boundary.

### Evidence storage
- Use a dedicated private Amazon S3 bucket for learner-uploaded evidence.
- Block public access; enable encryption and least-privilege bucket policies.
- The application server authorises an upload/download and issues a short-lived, narrowly scoped presigned URL.
- Store object keys and metadata in PostgreSQL, not public URLs.
- Validate file size, extension, MIME type, ownership, and upload completion. Consider malware scanning/quarantine before processing as the upload feature matures.
- Do not execute uploaded code in the application runtime.

### Custom business logic and asynchronous assessment
- Keep ordinary CRUD and domain operations in the application and Amplify Data API.
- Use AWS Lambda for trusted server-side operations that need secrets, privileged access, AI orchestration, or custom processing.
- Use Amazon SQS as the durable queue for assessment jobs. A submission is persisted first; the job is then enqueued with an idempotency key. Lambda workers process jobs with bounded concurrency, retries, visibility timeouts, and a dead-letter queue (DLQ).
- Persist job status, attempts, result provenance, and failure state in PostgreSQL. The UI can poll status initially; add push notifications only when needed.
- Make enqueueing and result writes idempotent so retries cannot create duplicate assessments. Do not lose a submission if the AI provider is unavailable.

Do not add Step Functions, EventBridge, API Gateway, ECS, or EKS to the MVP by default. Introduce one only for a demonstrated requirement such as multi-step orchestration, external webhook ingress, or sustained compute needs.

### AI
- Use Amazon Bedrock as the first AWS-native model-provider candidate, behind an internal server-side AI gateway.
- Do not hard-code a model. Evaluate model availability in the chosen region, structured-output quality, multilingual performance, latency, privacy/data terms, and cost on a consented test set before selection.
- Run deterministic checks first; send only the minimum necessary, consented evidence to the model.
- Store provider/model identifier, prompt and rubric versions, evidence references, usage/cost metadata, and evaluation status.
- Treat AI feedback as advisory, show its limitations, and provide human review/appeal for ambiguous or disputed results.
- If Bedrock does not meet quality, region, or cost requirements, the gateway may use another approved provider without changing domain logic.

### Operations and cost controls
- Use Amazon CloudWatch for application/worker logs, metrics, alarms, and operational troubleshooting. Redact personal data, evidence contents, tokens, and secrets from logs.
- Create AWS Budgets and billing alerts before deploying billable resources. Set conservative alarms and review actual usage regularly.
- Use AWS Secrets Manager for third-party credentials and secrets that cannot use IAM-based access. Never place secrets in Git, browser bundles, or logs.
- Use IAM roles with least privilege and separate permissions for deployment, application runtime, and workers.
- Define database backup retention and test restore before production launch. Define S3 lifecycle/retention and deletion procedures.

## Logical request flow
1. A learner uses the Next.js app hosted by Amplify.
2. Amplify Auth authenticates the user; the Data API and PostgreSQL RLS enforce row-level access.
3. The learner creates a submission record and requests an upload.
4. Trusted server logic verifies ownership and issues a short-lived S3 presigned upload URL.
5. After upload validation, an assessment job is added to SQS.
6. A Lambda worker retrieves the authorised evidence, performs deterministic checks, and calls Bedrock through the AI gateway when appropriate.
7. The worker validates structured output and writes an auditable evaluation to PostgreSQL.
8. The learner sees feedback and can request human review. A Passport entry is published only according to the learner's visibility settings and consent.

## Service selection summary
| Concern | Selected service | MVP usage |
|---|---|---|
| Web hosting and deployments | AWS Amplify Gen 3 | Yes |
| Authentication | Amplify managed auth | Yes |
| Relational database and Data API | Amplify managed PostgreSQL + Data API | Yes |
| Private evidence files | Amazon S3 | Yes, when file uploads are enabled |
| Trusted custom processing | AWS Lambda | For privileged operations and assessment worker |
| Durable assessment queue | Amazon SQS + DLQ | When asynchronous assessment is implemented |
| AI model | Amazon Bedrock | After model/region/cost validation |
| Logs and metrics | Amazon CloudWatch | Yes |
| Billing alerts | AWS Budgets | Before AWS deployment |
| Third-party secrets | AWS Secrets Manager | Only where required |
| Email delivery | Amazon SES | Later, if product notifications require it |
| Analytics | Defer selection | Add after product metrics are defined |

## Explicitly not selected for the MVP
- Separate Cognito user pools: use Amplify's managed auth unless a proven requirement requires an alternative.
- Separate RDS/Aurora database: use Amplify-managed PostgreSQL unless limits or capability gaps justify a migration.
- DynamoDB or a graph database: PostgreSQL is the initial system of record.
- API Gateway: not needed unless a public API/webhook boundary is required.
- Step Functions/EventBridge: defer until orchestration complexity warrants them.
- ECS/EKS/Kubernetes and microservices: avoid operational overhead.
- Blockchain, wallets, payment processing, and creator payouts: out of scope.

## Reliability and security requirements
- Enforce ownership and access with RLS and server-side checks; test cross-user negative cases.
- Use idempotency for queued jobs and result writes; configure retries and a DLQ.
- Set bounded Lambda concurrency and model token/file-size limits to control cost.
- Keep evidence private, use short-lived URLs, and support access revocation/deletion.
- Use timeouts and graceful degradation. Submission creation must remain available if AI is unavailable.
- Define backup, restore, retention, incident response, and data deletion before public launch.

## Preconditions before implementation
1. Verify Amplify Gen 3 availability and required features in the chosen AWS account and region.
2. Verify supported Next.js version/adapter and deployment path.
3. Confirm Amplify plan allowances, backend capacity, storage, data transfer, and all separately billed service costs.
4. Define the MVP learner segment, skill domain, evidence formats, and assessment policy.
5. Review schema, RLS, S3 bucket policy, presigned URL design, IAM permissions, and threat model.
6. Set budget alerts and a maximum acceptable monthly spend.
7. Approve backup/restore and retention/deletion policies.

## Official references
- [AWS Amplify Gen 3 getting started](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [Amplify backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html)
- [Amplify backend internals, auth, RLS, and data API](https://docs.aws.amazon.com/amplify/latest/userguide/backend-how-it-works.html)
- [Amplify for Next.js](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
- [Amplify pricing and plan allowances](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html)
- [Amplify integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations.html)
