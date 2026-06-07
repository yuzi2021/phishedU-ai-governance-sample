# Policy Mapping: PhishEdu Scenario Generator

This document maps PhishEdu controls to relevant regulatory requirements and governance frameworks. The mapping is indicative — it identifies related governance principles rather than claiming formal compliance certification.

---

## Framework references

| Abbreviation | Framework | Version |
|-------------|-----------|---------|
| **EU AI Act** | Regulation (EU) 2024/1689 — Artificial Intelligence Act | 2024 |
| **NIST AI RMF** | NIST AI Risk Management Framework | 1.0 (January 2023) |
| **ISO 42001** | ISO/IEC 42001 — AI Management System | 2023 |
| **GDPR** | General Data Protection Regulation (EU) 2016/679 | 2016 |

---

## Control-to-framework mapping

### Human oversight and content quality

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-001 · Human review before deployment | Art. 14 — Human oversight | Govern 1.1, Manage 2.2 | 6.1.2 — AI risk assessment | — |
| C-002 · SME review of prompt templates | Art. 9 — Risk management system | Measure 2.6 | 8.4 — AI system operation | — |
| C-003 · Periodic accuracy sampling | Art. 9(2) — Testing and monitoring | Measure 2.7, Manage 3.1 | 9.1 — Monitoring, measurement | — |

### Privacy and workplace fairness

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-004 · Aggregated reporting by default | Art. 10(5) — Data governance | Map 2.3 | 6.1.2 — Risk assessment | Art. 5(1)(c) — Data minimisation |
| C-005 · Purpose limitation documentation | — | Govern 1.5 | A.6.2.4 — Documentation of AI | Art. 5(1)(b) — Purpose limitation |
| C-006 · No disciplinary use policy | Art. 26(7) — Workplace obligations | Govern 1.2 | A.8.2 — Policy for responsible use | — |
| C-007 · Data retention limit | — | Manage 2.4 | A.6.2.6 — Data management | Art. 5(1)(e) — Storage limitation |

### Transparency and wellbeing

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-008 · Supportive tone policy | — | Map 5.1 — Impact characterisation | A.9.3 — Third-party engagement | — |
| C-009 · Advance staff notification | Art. 13 — Transparency | Govern 4.1 | A.9.4 — Communication | Art. 13 — Information to data subjects |
| C-010 · No public display of individual results | Art. 14 — Human oversight | Map 2.3 | A.6.2.4 — Documentation | Art. 5(1)(f) — Integrity and confidentiality |

### Content safety

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-011 · Scenario access controls | Art. 15 — Accuracy, robustness, cybersecurity | Manage 1.3 | A.6.2.5 — Access control | Art. 32 — Security of processing |
| C-012 · No credential-harvesting content | Art. 5 — Prohibited practices (social engineering) | Govern 1.2 | A.8.2 — Responsible use | — |
| C-013 · Redistribution prohibition | — | Govern 1.7 | A.8.3 — Terms of use | — |

### Technical security

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-014 · System prompt protection | Art. 15 — Cybersecurity | Manage 1.3 | A.7.4 — System security | Art. 32 — Security of processing |
| C-015 · Output content filtering | Art. 9 — Risk management | Measure 2.6 | A.7.3 — Output management | — |
| C-016 · Input validation | Art. 15 — Robustness | Manage 1.3 | A.7.2 — Input management | — |

### Children's data protection

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-017 · Fictional names only in prompts | — | Map 5.1 | A.6.2.4 — Documentation | Art. 5(1)(c) — Data minimisation |
| C-018 · Children's data exclusion in DPIA | Art. 9 — Risk management | Map 1.5 | 6.1.2 — Risk assessment | Art. 35 — DPIA; Recital 38 — Children |
| C-019 · Pre-deployment content review | Art. 14 — Human oversight | Manage 2.2 | 8.4 — Operation | — |

### Supply chain

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-020 · Vendor DPA | Art. 25 — Obligations of providers | Govern 6.1 | A.10.3 — Third-party and customer | Art. 28 — Processor obligations |
| C-021 · No personal data in API calls | — | Manage 2.4 | A.6.2.6 — Data management | Art. 5(1)(c) — Data minimisation |
| C-022 · Annual vendor terms review | Art. 9(9) — Ongoing monitoring | Govern 6.2 | A.10.3 — Supplier management | Art. 28(3)(h) — Audits |

### Organisational governance

| Control | EU AI Act | NIST AI RMF | ISO 42001 | GDPR |
|---------|-----------|-------------|-----------|------|
| C-023 · System scope documentation | Art. 13 — Transparency | Govern 1.1 | A.5.3 — AI policy | — |
| C-024 · Complementary measures guidance | — | Govern 2.1 | A.5.4 — Roles and responsibilities | — |

---

## Notes on classification

**EU AI Act risk classification:** PhishEdu is not explicitly listed as a high-risk AI system under Annex III of the EU AI Act. However, because it processes workplace behavioural data and operates in educational environments, governance practices should anticipate potential classification considerations — particularly under Article 6(2) if the system were integrated with employment decision-making processes. The current design includes explicit controls (C-006, C-004) to prevent this.

**GDPR considerations:** The system processes workplace behavioural data (staff responses to simulations). This requires a lawful basis under Article 6, a DPIA under Article 35 where processing is likely to result in high risk, and appropriate data minimisation. The proximity to children's data in educational settings requires additional safeguards even though the system does not directly process children's personal data.
