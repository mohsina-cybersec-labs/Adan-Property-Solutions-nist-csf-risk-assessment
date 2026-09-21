# NIST CSF 2.0 Cybersecurity Risk Assessment

A complete, control-by-control cybersecurity risk assessment of a live production business, conducted against all 106 subcategories of the NIST Cybersecurity Framework 2.0, with risk scoring per NIST SP 800-30 Rev. 1.

This is not a classroom exercise against a fictional company. The assessed entity is a real single-member LLC processing approximately 29,000 records of regulated consumer personal information through a Python automation pipeline and a cloud CRM, conducting SMS outreach under the Telephone Consumer Protection Act. I own and operate that business, and I performed this assessment on it.

---

## Results

| Measure | Result |
|---|---|
| Assets inventoried | 43 |
| Data flows mapped | 22, across 3 trust boundaries |
| Third-party providers assessed | 10 |
| Threat sources modeled | 10 |
| Threat events modeled | 21, mapped to MITRE ATT&CK |
| CSF 2.0 subcategories assessed | 106 enumerated, 98 in scope, 8 excluded with rationale |
| Implemented / Partial / Not Implemented | 16 / 35 / 47 |
| Risks identified | 22 (0 Critical, 16 High, 5 Moderate, 1 Very Low) |
| Aggregate inherent risk | 329 |
| Aggregate residual risk | 245 |
| Risk reduction from existing controls | 25.5% |
| Control strengths documented | 14 |
| Remediation effort planned | 58 hours, $160 |

## Central finding

**The environment is well configured and poorly instrumented.**

Prevention controls are respectable: full-disk encryption, end-to-end encrypted backup, multi-factor authentication on every account, least-privilege contractor access, verified media sanitization at device disposal, and commercial Do Not Call scrubbing all operate as intended. IDENTIFY rated 10 Implemented.

The ability to know whether those controls are still working is largely absent. DETECT, RESPOND, and RECOVER rated zero Implemented between them. Of the six highest-scoring threat events, four would fail silently, producing no signal the operator could act on. A failed Do Not Call scrub, a misconfigured opt-out workflow, a leaked credential, or a vendor breach would each be learned about from a demand letter, a suspension notice, or a third party.

The control rating that explains the rest is PR.PS-04, log records generated and available for continuous monitoring: Not Implemented. That one rating accounts for the pattern across the entire threat model.

---

## Contents

### Report

| File | Description |
|---|---|
| [`report/Risk-Assessment-Report.pdf`](report/Risk-Assessment-Report.pdf) | 38-page assessment report |

### Artifacts

| File | Description |
|---|---|
| [`artifacts/asset-inventory.xlsx`](artifacts/asset-inventory.xlsx) | 43 assets across 7 tabs, with classification and CIA impact ratings |
| [`artifacts/threat-model.xlsx`](artifacts/threat-model.xlsx) | 10 threat sources, 21 events, ATT&CK mapped, inherent and residual scoring |
| [`artifacts/control-assessment.xlsx`](artifacts/control-assessment.xlsx) | All 106 CSF 2.0 subcategories, individually rated with evidence and gap statements |
| [`artifacts/risk-register.xlsx`](artifacts/risk-register.xlsx) | 22 consolidated risks, treatment decisions, residual heat map |
| [`artifacts/remediation-roadmap.xlsx`](artifacts/remediation-roadmap.xlsx) | 22 POA&M items with execution steps, effort, cost, dependencies, and closure evidence |

### Diagrams

| File | Description |
|---|---|
| [`diagrams/data-flow-diagram.svg`](diagrams/data-flow-diagram.svg) | Level 1 diagram, 22 flows, 3 trust boundaries, full flow inventory |
| [`diagrams/data-flow-diagram.png`](diagrams/data-flow-diagram.png) | Same diagram, raster format |

---

## Method

The assessment ran in seven sequenced phases, each supplying the inputs for the next:

1. Scope definition and structured intake
2. Asset inventory and classification
3. Level 1 data flow and trust boundary mapping
4. Threat modeling and scoring
5. CSF 2.0 control assessment across all six Functions
6. Risk register consolidation and treatment decisions
7. Plan of Action and Milestones

Because of that sequence, every risk rating is traceable in three directions: to the assets it affects, to the scored threat events justifying its likelihood and impact, and to the CSF subcategories establishing the control gap. A reviewer can check any conclusion against the evidence underneath it. Nothing here has to be taken on assertion.

## Decisions worth surfacing

**All 106 subcategories are enumerated, including the excluded ones.** Eight were scoped out. Each carries a written exclusion rationale so a reviewer can evaluate the judgment instead of taking it on trust.

**Supply Chain Risk Management was retained despite rating almost entirely Not Implemented.** Excluding it would have improved the appearance of the results while cutting the governance finding that matters most.

**Nation-state and APT actors were deliberately excluded from the adversary model.** A single-member lead generation company is not a plausible target, and modeling them would inflate every rating without informing a single decision. The exclusion is stated, not assumed, so it can be disagreed with explicitly.

**Fourteen control strengths are documented alongside the deficiencies.** An assessment recording only failures misrepresents the environment and gives the reader no basis for judging whether the deficiencies are typical or exceptional.

**One risk is formally accepted rather than mitigated,** with a named owner, written rationale, and defined reassessment triggers. A documented acceptance is a stronger governance position than an undocumented absence.

---

## Remediation status

| Tier | Window | Effort | Status |
|---|---|---|---|
| P0 | To Sept 15, 2026 | 5 hrs | Closed |
| P1 | Sept 16 to Oct 4, 2026 | 14 hrs | Closed |
| P2 | Oct 5 to Dec 3, 2026 | 32 hrs | Open |
| P3 | Dec 4 to Mar 2, 2027 | 7 hrs | Open |

Findings in the report are recorded as they stood on the assessment date of August 29, 2026, with P0 and P1 closures recorded on September 16, 2026. A finding closes when the evidence artifact named in the POA&M exists and has been verified, not when the work is done.

---

## Limitations

Stated in full in Section 2.7 of the report, and material to interpreting every rating:

- **Self-assessment.** The assessor, the system administrator, and the owner of every risk are the same person. No independent validation was performed and no structural safeguard against optimistic rating exists.
- **Vendor posture evaluated from public information only.** No audit rights are held under any service agreement. Where a vendor's internal controls are unknown, they are recorded as unknown. No assumption of adequacy or deficiency is made.
- **Point-in-time.** A snapshot, not continuous assurance.
- **Qualitative scoring.** Ratings support prioritization, not financial forecasting.
- **No control effectiveness testing.** With one exception, controls were assessed as designed and configured, not as tested.

## Sanitization

This is the published version. Third-party service providers are identified by function rather than by name, and product-specific technology identifiers are generalized. Consumer data, credentials, account identifiers, and evidence artifacts are excluded entirely. The analysis, ratings, methodology, and findings are unchanged from the internal version.

---

## References

- NIST, *The NIST Cybersecurity Framework (CSF) 2.0*, NIST CSWP 29, February 2024
- NIST, *Guide for Conducting Risk Assessments*, SP 800-30 Rev. 1, September 2012
- NIST, *Standards for Security Categorization of Federal Information and Information Systems*, FIPS 199, February 2004
- MITRE, *ATT&CK for Enterprise*, v15

---

**Mohsin Adan** · CompTIA Security+ (SY0-701) · B.A.S. Cybersecurity, George Mason University
