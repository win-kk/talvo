# Talvo

**Learn it. Prove it. Share it.**

Talvo is a proposed peer-powered skill development network connecting personalised learning, practical missions, evidence-based skills, and human collaboration.

> Project status: discovery and planning. The AWS-first architecture is selected and documented, but the application and cloud resources have not yet been created.

## The problem we want to solve
Learning content is abundant, but turning learning into demonstrable ability is fragmented. Learners need help deciding what to practise, completing meaningful work, receiving useful feedback, and showing credible evidence of what they can do.

## Product direction
1. Discover a skill goal and map current abilities and gaps.
2. Follow practical, adaptive missions.
3. Submit evidence such as a project, website, design, or written work.
4. Receive transparent rubric-based feedback, with AI assistance and human review where appropriate.
5. Build a shareable Skill Passport that explains the evidence and assessment method.
6. Contribute missions, reviews, and collaboration to the community.

## MVP hypothesis
Start with one learner segment and one skill domain. Validate a narrow end-to-end loop: goal → Skill Map → mission → evidence → feedback → shareable Passport.

The initial scope may include basic skill discovery, a small mission library, evidence submission, limited AI-assisted rubric evaluation, basic peer review, and a minimal Creator Studio.

Payments, cash withdrawals, advanced collaboration matching, employer/university integrations, and blockchain are out of scope until separately validated.

## Selected technology architecture
- **Cloud platform:** AWS Amplify Gen 3.
- **Application:** Next.js + TypeScript.
- **Core backend:** Amplify-managed PostgreSQL, authentication, and Data API.
- **Evidence storage:** private Amazon S3, accessed through server-authorised, short-lived upload/download URLs.
- **Custom processing:** AWS Lambda.
- **Durable evaluation jobs:** Amazon SQS with Lambda workers, introduced for asynchronous assessment.
- **AI:** Amazon Bedrock behind a server-side AI gateway; select the model only after quality, region, privacy, and cost evaluation.
- **Operations:** Amazon CloudWatch and AWS Budgets.
- **Deployment:** GitHub → AWS Amplify, with isolated preview and production environments.

This is a modular monolith, not a microservices architecture. Use Amplify's integrated capabilities first and add AWS services only for clear requirements. Do not provision a separate Cognito, RDS, API Gateway, or container platform unless a documented limitation justifies it.

See [ARCHITECTURE.md](ARCHITECTURE.md), [ADR 0001](docs/adr/0001-aws-amplify-platform.md), and [ADR 0002](docs/adr/0002-aws-first-mvp-architecture.md).

## Repository guide
- AGENTS.md — contributor and AI-agent instructions.
- PRODUCT.md — product problem, users, scope, requirements, and success measures.
- ARCHITECTURE.md — selected system architecture and service boundaries.
- DEVELOPMENT.md — development principles and future engineering workflow.
- TASKS.md — current status, discovery work, and readiness gates.
- docs/ — supporting product and technical specifications.
- STANDARD.md, templates/, checklists/, prompts/, examples/ — retained WKK Project Standard reference materials.

## Working principles
- Evidence over badges and unsupported claims.
- Transparent assessment methods and limitations.
- Private evidence by default; explicit consent for sharing and AI processing.
- Small, accessible, achievable learning missions.
- AI is advisory unless a specific validated check supports stronger claims.
- Human ownership of consequential product, security, and privacy decisions.

## Current next step
Validate the initial learner segment, skill domain, and core problem. Then complete AWS account/region, security, cost, and implementation readiness checks before scaffolding the application. No AWS resources or paid services are authorised or confirmed as created.
