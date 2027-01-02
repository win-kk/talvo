# ADR 0001: Select AWS Amplify as Talvo's cloud platform

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision owner:** Talvo project owner

## Context
Talvo needs a managed platform for hosting a Next.js application and supporting backend capabilities. The earlier planning documents described Vercel and Supabase as candidates, but the project owner selected AWS Amplify.

## Decision
Use AWS Amplify as Talvo's cloud platform. The target generation is Amplify Gen 3, subject to verifying availability and suitability in the project's AWS account and selected region. The detailed AWS-first MVP architecture is recorded separately in [ADR 0002](0002-aws-first-mvp-architecture.md).

Keep Next.js + TypeScript as the application framework. Use Amplify's integrated hosting and managed backend capabilities as the default foundation. Add other AWS services only where a documented product or technical requirement justifies them.

## Consequences
- Architecture and deployment planning are AWS-first.
- The team must verify account and region availability, supported framework versions, quotas, pricing, and service maturity before implementation.
- IAM least privilege, environment isolation, cost budgets, backups, logging, and recovery are explicit readiness requirements.
- Data authorization and private evidence access require dedicated security tests; managed defaults are not assumed to satisfy Talvo's access model.
- Vercel + Supabase are no longer the planned default. Reconsideration requires an explicit decision and documented trade-offs.

## References
- [AWS Amplify Gen 3 getting started](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html)
- [AWS Amplify for Next.js](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
- [AWS Amplify backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html)

## Follow-up
See ADR 0002 for the selected service architecture and pre-implementation checks.
