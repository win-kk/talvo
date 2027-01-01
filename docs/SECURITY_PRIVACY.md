# Talvo — Security and Privacy

**Status:** Requirements baseline; not a legal compliance claim.

## Data categories
Potential data includes account identifiers, profile details, goals, skill records, mission activity, uploaded evidence, repository links, assessment results, peer feedback, moderation reports, and operational logs. Collect only what is needed.

## Privacy principles
- Explain what is collected, why, who can access it, and retention periods.
- Keep learner evidence private by default.
- Make Passport sharing opt-in, granular, previewable, and revocable.
- Obtain explicit consent before connecting repositories or sending evidence to AI providers.
- Offer account/data deletion and document backup deletion limits.
- Avoid collecting sensitive personal data unless essential and justified.

## Threats and baseline controls
| Threat | Control |
|---|---|
| Cross-user evidence exposure | Server-side authorization, RLS tests, private storage, signed URLs |
| Over-broad GitHub access | Least-privilege scopes, explicit consent, revocation |
| Malicious upload | Type/size limits, scanning where feasible, isolated processing |
| Unsafe URL/SSRF | URL validation, safe fetch proxy, block private/internal ranges |
| Prompt injection | Treat evidence as untrusted; isolate tools and validate output |
| Account takeover | Secure authentication, session controls, rate limits |
| Reviewer abuse/bias | Conflict declarations, reports, audit trail, appeal |
| Data leakage through logs | Redaction, access controls, retention limits |
| AI provider exposure | Data minimisation, approved terms, no secrets |
| Fraudulent skill claims | Evidence provenance, transparent status, human review where needed |

## Repository evidence
Prefer user-provided public links initially. If OAuth integration is added, request minimum scopes, explain accessed repositories/data, avoid write permission unless required, and support disconnect/revocation. Do not inspect private repositories without explicit consent.

## Access control
Define resource-level permissions for learner, creator, reviewer, moderator, and administrator. Role membership alone must not grant access to private evidence. Test multiple identities and negative cases.

## Retention and deletion
Specify retention for raw uploads, extracted content, AI prompts/outputs, review records, logs, and backups. Deletion should propagate to derived data where feasible. Explain records retained for safety, fraud, or legal reasons.

## Operational security
Use managed secrets, least-privilege service accounts, dependency scanning, secure headers, rate limits, audit logs, encrypted backups, restore testing, and incident response. Never execute untrusted code in the main application server.

## Launch checklist
- [ ] Data inventory and purpose documented.
- [ ] Privacy notice and consent reviewed.
- [ ] Public/private defaults tested.
- [ ] RLS and server authorization tests pass.
- [ ] Upload and URL handling reviewed.
- [ ] AI provider data terms reviewed.
- [ ] Retention/deletion process tested.
- [ ] Incident and vulnerability reporting process defined.
- [ ] Security review completed for auth, storage, and integrations.

Legal obligations depend on launch markets, data types, and providers; obtain qualified review before launch.
