# ADR 0001: Select AWS Amplify as Talvo's cloud platform

- **Status:** Accepted
- **Date:** 2027-01-02
- **Decision owner:** Talvo project owner

## Context
Talvo needs a managed platform for hosting a Next.js application and supporting backend capabilities. The earlier planning documents described Vercel and Supabase as candidates, but the project owner has selected AWS Amplify.

## Decision
Use AWS Amplify as Talvo's cloud platform. Evaluate the current Amplify Gen 3 experience as the default path for a new application, because current AWS documentation recommends Gen 3 for new apps and describes an integrated managed hosting, PostgreSQL, sign-in, and data API offering.

Keep Next.js + TypeScript as the frontend candidate pending a compatibility check against the currently supported Amplify adapter and Next.js versions. Prefer Amplify-managed backend capabilities where they satisfy requirements; use additional AWS services only when a documented need justifies them.

## Consequences
- Architecture and deployment planning will be AWS-first.
- The team must verify Amplify generation, account and region availability, Next.js support, quotas, pricing, and service maturity before implementation.
- IAM least privilege, environment isolation, cost budgets, backups, logging, and recovery become explicit readiness requirements.
- Data authorization and private evidence access require dedicated security tests; managed defaults are not assumed to satisfy Talvo's access model.
- Vercel + Supabase are no longer the planned default. Reconsideration requires an explicit decision and documented trade-offs.

## References
- [AWS Amplify for Next.js](https://docs.aws.amazon.com/amplify/latest/userguide/ssr-amplify-support.html)
- [AWS Amplify backend](https://docs.aws.amazon.com/amplify/latest/userguide/deploy-backend.html)
- [Amplify Gen 2/Next.js documentation](https://docs.amplify.aws/nextjs/)

## Follow-up
Confirm AWS account/region fit, exact Amplify generation and backend capabilities, storage approach, async evaluation architecture, and monthly cost envelope before scaffolding.
