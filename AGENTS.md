# Talvo Agent and Contributor Instructions

## First actions
1. Read README.md, PRODUCT.md, ARCHITECTURE.md, DEVELOPMENT.md, and TASKS.md.
2. Read STANDARD.md for the retained WKK Project Standard principles.
3. Inspect the actual repository, branch, files, and current implementation before proposing or making changes.
4. Separate verified facts, assumptions, and open decisions.

## Project status and guardrails
Talvo is currently in discovery and planning. AWS Amplify is the selected cloud platform. Do not claim that an application, AWS resource, database, integration, or deployment exists unless repository or AWS evidence confirms it. Do not start substantial application implementation until the product and technical readiness gate is approved.

## Product principles
- Build a peer-powered skill development network, not merely a video-course marketplace.
- Prioritise practical missions, evidence, transparent feedback, and a useful Skill Passport.
- Keep the first release narrow: one validated learner segment and one skill domain.
- AI-generated skill claims and evaluations are advisory and fallible; expose evidence, rubric, method, and limitations.
- Never describe the Passport as an accredited qualification or guarantee of competence.
- Keep learner evidence private by default and require explicit consent for sharing or AI processing.

## Engineering rules
- Follow the approved AWS Amplify direction documented in ARCHITECTURE.md and its ADR; do not silently reintroduce Vercel/Supabase.
- Preserve existing WKK Project Standard reference materials.
- Do not invent requirements, APIs, files, credentials, research findings, tests, or deployment results.
- Prefer small, reviewable changes and follow approved architecture.
- Treat uploaded evidence, external URLs, repository content, prompts, and model output as untrusted.
- Never execute untrusted code on the main application server.
- Keep secrets out of source control, logs, and browser bundles.
- Test authorization and cross-user data isolation, not only happy paths.
- Avoid premature blockchain, microservices, graph databases, payment systems, or custom video infrastructure.

## Multi-agent work
Assign one coordinator, bounded responsibilities, and clear file ownership. Avoid concurrent edits to the same file. Treat agent output as unverified until reviewed and tested.

## Approval gates
Obtain human approval before destructive data changes, authentication/authorization or privacy-boundary changes, major architecture changes, production deployments, material spending, external communications, or actions affecting real users.

## Verification and reporting
Run relevant checks when available. Report exact changes and checks honestly, distinguishing passed, failed, and not run. Document limitations and unresolved risks.
