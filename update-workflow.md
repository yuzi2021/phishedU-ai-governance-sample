# Library Update Workflow: PhishEdu AI Governance Content

This document describes the process for maintaining accuracy, consistency, and completeness of PhishEdu's AI governance documentation as the product, regulatory landscape, and threat environment evolve.

---

## 1. Triggers for review

A governance documentation update is triggered when any of the following occur:

| Trigger type | Examples | Expected response time |
|-------------|----------|----------------------|
| **Regulatory change** | New EU AI Act delegated acts, updated EDPB guidelines, NIST AI RMF updates, ISO 42001 amendments | Within 30 days of publication |
| **Product change** | New AI feature, changed LLM provider, new data category, new user group, architecture change | Before deployment of the change |
| **Threat landscape change** | New phishing technique, AI-generated threat evolution, education-sector-specific attack trend | Within the next scheduled review cycle |
| **Incident or near-miss** | Content safety failure, data handling concern, user complaint, control failure | Within 7 days |
| **Scheduled review** | Regular 6-month review cycle | As scheduled |

---

## 2. Review process

### Step 1 — Identify scope of change

Determine which governance artefacts are affected by the trigger:

- [ ] AI system card — has the system purpose, users, data categories, or risk level changed?
- [ ] Risk register — are new risks introduced, or have existing risk assessments changed?
- [ ] Control library — do existing controls still address the risks, or are new controls needed?
- [ ] Policy mapping — have regulatory requirements changed, or do mappings need updating?
- [ ] Machine-readable metadata (JSON) — does the structured data reflect the current state?

### Step 2 — Gather input from stakeholders

| Stakeholder | Input needed |
|-------------|-------------|
| Developer | Technical changes, architecture updates, third-party component changes |
| Training administrator | User feedback, operational issues, training effectiveness data |
| Legal / compliance advisor | Regulatory interpretation, policy review |
| Cybersecurity SME | Threat landscape updates, control adequacy assessment |

For a small project, the developer may fulfil multiple roles. The principle remains: no governance update should rely on a single perspective.

### Step 3 — Update human-readable documentation

- Update affected Markdown files (system card, risk register, policy mapping)
- Ensure risk assessments reflect current likelihood and impact
- Add new controls where gaps are identified
- Mark deprecated controls as `deprecated` with rationale rather than silently deleting them
- Update the `Last reviewed` date on the system card

### Step 4 — Update machine-readable metadata

- Update `governance-metadata.json` to reflect all changes made to human-readable documentation
- Ensure consistency between Markdown and JSON representations
- Update `last_updated` field
- Validate JSON structure (no syntax errors, all required fields present)

```bash
# Example validation check
python3 -c "import json; json.load(open('governance-metadata.json')); print('Valid JSON')"
```

### Step 5 — Validate consistency

Cross-check that:

- Every risk in the register has at least one mapped control
- Every control is referenced by at least one risk
- Policy mapping covers all controls
- JSON metadata matches human-readable documentation
- No orphaned risk IDs or control IDs exist
- Deprecated items are clearly marked, not silently removed

### Step 6 — Record version history

| Field | Value |
|-------|-------|
| Update date | [date] |
| Trigger | [regulatory change / product change / scheduled review / incident] |
| Artefacts updated | [list of files changed] |
| Summary of changes | [brief description] |
| Reviewed by | [name and role] |
| Next scheduled review | [date] |

---

## 3. Version history

| Date | Trigger | Changes | Reviewed by |
|------|---------|---------|-------------|
| 2026-06-07 | Initial creation | All governance artefacts created | Sarah Sandström (developer) |

---

## 4. Principles

**Accuracy over completeness.** It is better to have a small, accurate governance library than a large one with outdated or unverified content.

**Deprecate, don't delete.** When a risk is no longer relevant or a control is replaced, mark it as deprecated with a rationale and date. This preserves audit trail and supports future review.

**Machine-readable and human-readable in sync.** The JSON metadata and the Markdown documentation must always reflect the same state. If they diverge, the human-readable version is authoritative and the JSON must be updated to match.

**Governance before deployment.** Any new AI feature or significant change to an existing feature should have its governance documentation updated before the change is deployed, not after.
