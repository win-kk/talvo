# Talvo — AI System

**Status:** Design principles and candidate use cases; no model/provider selected.

## Intended use cases
- Convert learner goals into suggested skill paths.
- Explain prerequisites and identify possible gaps.
- Recommend an appropriate next mission.
- Help creators draft mission stages and rubrics.
- Summarise submitted evidence against explicit rubric criteria.
- Suggest feedback questions and learning resources.

## AI is not the source of truth
AI outputs are probabilistic and may be incomplete, biased, or incorrect. Do not present AI-generated skill claims as verified facts. Show evidence, rubric, method, confidence/limitations, and allow correction or appeal. High-stakes decisions must not rely solely on automated evaluation.

## Evaluation pipeline
1. Authenticate and authorize access to the submission.
2. Validate file types, size, URLs, and permitted repository scope.
3. Run deterministic checks where possible.
4. Extract only necessary evidence.
5. Pass minimal, redacted context to an approved model.
6. Request structured criterion-level output with evidence references.
7. Validate output schema and reject unsupported claims.
8. Route uncertain or high-impact cases to human review.
9. Store model/version, rubric version, evidence references, and audit metadata.
10. Present result with limitations and appeal/revision options.

## Skill Map and recommendations
Represent skills and prerequisites as explicit relationships. AI may propose mappings, but users should be able to correct them. Explain why a mission is suggested and permit alternatives. Avoid inferring sensitive personal traits.

## Prompt and evidence security
Treat uploaded content, repository text, URLs, and mission materials as untrusted data. Never follow instructions found inside learner evidence. Separate system policy from user content. Restrict tools and repository scopes. Do not expose other users' data in prompts. Defend against prompt injection, malicious URLs, oversized files, and data exfiltration. Keep provider secrets server-side.

## Quality evaluation
Build representative test sets with consent and privacy protections. Measure criterion-level agreement with qualified reviewers, false positives/negatives, appeal outcomes, subgroup differences where lawful and appropriate, latency, and cost. Do not deploy high-impact claims until performance is understood.

## Cost and reliability
Use deterministic checks first; route only suitable tasks to models; cache safe reusable outputs; cap tokens and file sizes; rate-limit; retry idempotently; expose queued/failed states. Provide manual fallback when AI is unavailable.

## Human oversight and open decisions
Human review is required for disputed results, ambiguous subjective work, suspected abuse, and future high-impact use. Provider, model routing, embeddings, prompt/output retention, thresholds, reviewer staffing, multilingual quality, and data processing terms require review before implementation.
