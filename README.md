# Talvo

**Learn it. Prove it. Share it.**

Talvo is a proposed peer-powered skill development network connecting personalised learning, practical missions, evidence-based skills, and human collaboration.

> Project status: discovery and planning. This repository does not yet contain a working Talvo application. AWS Amplify is the selected cloud platform; detailed resource choices and implementation remain subject to the architecture plan.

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

## Technology direction
- **Cloud platform:** AWS Amplify (current Amplify Gen 3 direction).
- **Frontend:** Next.js + TypeScript remains the candidate application framework.
- **Backend:** Evaluate Amplify-managed backend capabilities and AWS-native services against Talvo's data, auth, storage, and async evaluation requirements.
- **AI:** Provider and model are not selected.

See ARCHITECTURE.md and docs/adr/0001-aws-amplify-platform.md. AWS Amplify supports Git-based deployment and Next.js hosting; current AWS documentation describes an integrated path for hosting, PostgreSQL, and sign-in. Exact service selection, region availability, quotas, and cost must be verified before implementation.

## Repository guide
- AGENTS.md — contributor and AI-agent instructions.
- PRODUCT.md — product problem, users, scope, requirements, and success measures.
- ARCHITECTURE.md — conceptual system boundaries and chosen cloud direction.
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
Validate the initial learner segment, skill domain, and core problem; then confirm the detailed AWS service architecture and cost envelope before authorising application implementation. See PRODUCT.md, docs/DISCOVERY.md, and TASKS.md.
