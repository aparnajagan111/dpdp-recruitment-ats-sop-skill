# dpdp-recruitment-ats-sop-skill
DPDP recruitment &amp; ATS data protection skill — SOP, native Mermaid flowcharts, JSON compliance schemas, and AI/GenAI overlay
# DPDP Recruitment & ATS Data Protection Skill

**Compliance-as-Code edition.** A Claude skill + machine-readable schemas + native flowcharts for protecting candidate personal data under India's DPDP Act, 2023 and DPDP Rules, 2025.

> **Core principle:** Recruitment for prospective candidates is not automatically covered by the "employment" legitimate use under Section 7(b). Every activity needs an assessed ground.

## Compliance Roadmap

```mermaid
flowchart LR
    A[Define Recruitment Purpose] --> B[Identify Required Data]
    B --> C[Assess Ground: Sec 7b vs Sec 6 Consent]
    C --> D[Publish Sec 5 Notice]
    D --> E[ATS + Access Controls]
    E --> F[Collect & Store Securely]
    F --> G[Rights: Sec 11-14]
    F --> H[Retention & Erasure: Sec 8-7]
    F --> I[Breach: Sec 8-6 / Rule 7]
    E --> J[Processor DPA: Sec 8-2]
```

## Repo Map
- `SKILL.md` — Claude skill instructions
- `ATS and DPDP.pdf` — full recruitment SOP (v1.0)
- `process-flowcharts.md` — native Mermaid flowcharts
- `schemas/candidate-data-map.schema.json` — maps data categories to purposes, legal grounds & AI overlay
- `schemas/ats-dpa-rules.schema.json` — processor/vendor DPA compliance rules
- `schemas/retention-decision.schema.json` — retention & erasure decision logic
- `examples/sample-candidate-record.json` — sanitized sample record

## Machine-Readable Compliance
The schemas turn policy into checkable rules:
- Legal ground must be `consent_sec6` or `legitimate_use_sec7b` with evidence ref.
- ATS vendor cannot be activated unless DPA & security fields are present.
- Retention requires a documented basis and erasure trigger.
- AI overlay requires `humanReviewRequired: true` and bias-test evidence if decision-impacting.

## Guardrails
- Not legal advice or a certification.
- Commencement: Sec 6(9) — 13 Nov 2026; principal provisions & Rules — **13 May 2027**. Verify Gazette notifications.
- Sanitized template: no real candidate data or client records.

*Built in public, one small commit at a time.*
