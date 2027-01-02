# ADR 0002: Select AWS-first MVP architecture

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision owner:** Talvo project owner

## Context
Talvo needs a low-operational-overhead architecture for a small team. The MVP must support authenticated learners, relational skill and mission data, private evidence uploads, auditable assessment, and optional AI feedback. The team prioritises simplicity, scalability, and low initial cost.

## Decision
Adopt a modular monolith on AWS Amplify Gen 3, with managed AWS services added only for specific requirements.

### Selected components
1. **Next.js + TypeScript on AWS Amplify Gen 3** for the web application, Git-connected builds, hosting, previews, and environment management.
2. **Amplify-managed PostgreSQL, managed authentication, and Data API** as the initial application backend and system of record. Use explicit SQL migrations, grants, and row-level security (RLS).
3. **Private Amazon S3** for uploaded learner evidence. Keep Block Public Access enabled; store object keys/metadata in PostgreSQL and issue short-lived presigned URLs only after server-side authorization.
4. **AWS Lambda** for trusted custom processing, privileged operations, and assessment workers.
5. **Amazon SQS with a dead-letter queue** for durable asynchronous assessment jobs. Use idempotency, bounded retries, visibility timeouts, and bounded concurrency.
6. **Amazon Bedrock** as the first AI provider candidate, accessed only through a server-side AI gateway using IAM. Select a specific model only after evaluating quality, region availability, multilingual performance, data terms, latency, and cost.
7. **Amazon CloudWatch** for logs, metrics, and alarms; **AWS Budgets** for cost alerts before deployment.
8. **AWS Secrets Manager** only for third-party secrets that cannot use IAM-based access. Prefer IAM roles for AWS-native service access.

### Architectural boundaries
- PostgreSQL is the initial system of record. Model the Skill Map as relational skill/prerequisite tables; do not add a graph database.
- The Amplify Data API handles ordinary data access with RLS. Privileged actions remain server-side.
- S3 stores file bytes; PostgreSQL stores metadata and object keys.
- SQS messages carry identifiers and minimal metadata, never evidence bytes or secrets.
- AI provider calls remain behind an internal adapter so a provider can be changed without rewriting domain logic.
- The browser never receives AWS credentials, Bedrock permissions, database credentials, or privileged service-role secrets.

### Explicitly deferred
Do not add separate Cognito user pools, RDS/Aurora, DynamoDB, API Gateway, Step Functions, EventBridge, ECS/EKS, Kubernetes, microservices, blockchain, payments, or creator payouts for the MVP unless a concrete requirement is documented and approved. Amazon SES is a later option for transactional email, not a launch dependency.

## Consequences
- The team can ship the initial learning-to-evidence loop without operating a distributed system.
- Amplify-managed backend capabilities reduce infrastructure setup, but RLS, IAM, S3 policies, and server-side authorization still require careful design and testing.
- SQS/Lambda add operational cost and configuration; introduce them when asynchronous assessment is implemented, not as unused infrastructure on day one.
- Bedrock is a provider candidate, not a guarantee of the best model or lowest cost. The model decision remains gated by evaluation.
- Amplify plan allowances do not cover every AWS service. S3, SQS, Lambda, Bedrock, CloudWatch, and other usage may be separately billed. Set budgets and alerts and verify current regional pricing before provisioning.
- The selected architecture does not authorise AWS resource creation, paid usage, or production deployment.

## Preconditions
- Verify Amplify Gen 3 and required integrations in the selected AWS account and region.
- Verify the current Next.js adapter/version support and deployment workflow.
- Review Amplify plan allowances, database capacity, backup/restore, quotas, and all separate service costs.
- Approve the MVP segment, domain, evidence formats, and assessment policy.
- Review database grants/RLS, IAM roles, S3 policies, presigned URL flow, queue failure handling, and data retention.
- Establish a maximum monthly spend and AWS Budgets alerts before creating billable resources.

## References
- [Amplify Gen 3 getting started](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [Amplify backend and PostgreSQL/auth/Data API](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html)
- [Amplify backend internals and RLS](https://docs.aws.amazon.com/amplify/latest/userguide/backend-how-it-works.html)
- [Amplify integrations](https://docs.aws.amazon.com/amplify/latest/userguide/integrations.html)
- [Amplify pricing and allowances](https://docs.aws.amazon.com/amplify/latest/userguide/pricing.html)
- [Amplify Next.js support](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
