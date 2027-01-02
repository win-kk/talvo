# Talvo — AI System

**Status:** Design principles and candidate use cases. Amazon Bedrock is the selected first AWS-native provider candidate, but no model has been selected or deployed.

## Intended use cases
- Convert learner goals into suggested skill paths.
- Explain prerequisites and identify possible gaps.
- Recommend an appropriate next mission.
- Help creators draft mission stages and rubrics.
- Summarise submitted evidence against explicit rubric criteria.
- Suggest feedback questions and learning resources.

## Provider architecture
Use an internal server-side AI gateway. Amazon Bedrock is the first provider to evaluate because it integrates with the selected AWS platform and can use IAM-based access. Keep model selection and provider-specific request formats behind the gateway. A different approved provider may be used if Bedrock fails region, quality, multilingual, privacy, latency, or cost requirements.

Do not call Bedrock directly from browser code. Use least-privilege IAM permissions and do not store AWS credentials in application configuration or source control.

## Evaluation pipeline
1. Authenticate and authorise access to the submission.
2. Validate file types, size, URLs, and permitted repository scope.
3. Run deterministic checks where possible.
4. Extract only necessary evidence.
5. Confirm the learner has consented to AI processing; redact/minimise context.
6. Pass the minimal context to the selected Bedrock model through the AI gateway.
7. Request structured criterion-level output with evidence references.
8. Validate output schema and reject unsupported claims.
9. Route uncertain or high-impact cases to human review.
10. Store provider/model, prompt/rubric versions, evidence references, usage/cost metadata, and audit status.
11. Present result with limitations and appeal/revision options.

## AI is not the source of truth
AI outputs are probabilistic and may be incomplete, biased, or incorrect. Do not present AI-generated skill claims as verified facts. Show evidence, rubric, method, confidence/limitations, and allow correction or appeal. High-stakes decisions must not rely solely on automated evaluation.

## Skill Map and recommendations
Represent skills and prerequisites as explicit relationships. AI may propose mappings, but users should be able to correct them. Explain why a mission is suggested and permit alternatives. Avoid inferring sensitive personal traits.

## Prompt and evidence security
Treat uploaded content, repository text, URLs, and mission materials as untrusted data. Never follow instructions found inside learner evidence. Separate system policy from user content. Restrict tools and repository scopes. Do not expose other users' data in prompts. Defend against prompt injection, malicious URLs, oversized files, and data exfiltration. Keep provider access server-side.

## Quality evaluation
Build representative test sets with consent and privacy protections. Measure criterion-level agreement with qualified reviewers, false positives/negatives, appeal outcomes, subgroup differences where lawful and appropriate, latency, and cost. Evaluate target languages before launch. Do not deploy high-impact claims until performance is understood.

## Cost and reliability
Use deterministic checks first; route only suitable tasks to models; cache safe reusable outputs; cap tokens and file sizes; rate-limit; cap worker concurrency; retry idempotently; expose queued/failed states. Provide manual fallback when AI is unavailable.

## Human oversight and open decisions
Human review is required for disputed results, ambiguous subjective work, suspected abuse, and future high-impact use. Exact model, region, prompt/output retention, thresholds, reviewer staffing, multilingual quality, and Bedrock data-processing terms require review before implementation.
