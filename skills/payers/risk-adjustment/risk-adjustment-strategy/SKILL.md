---
name: risk-adjustment-strategy
description: Plans risk-adjustment methodology, documentation review and model transition analysis for a defined program and year. Use for strategic and audit-readiness reasoning; use risk-adjustment for calculation pipelines.
---

# Risk Adjustment Strategy

Develop an evidence-based program plan that reflects documented patient conditions, not a strategy to manufacture diagnoses or maximize unsupported payment.

## Establish the model and population

Identify the program (such as Medicare Advantage, ACA or Medicaid), population, payment year, diagnosis collection period, segment, data cut and authoritative model documents. Confirm model versions, crosswalks, hierarchies, coefficients, interaction rules, blend weights, normalization and payment adjustments from the applicable year's releases; do not project historical transition schedules forward. Distinguish an estimated model score from a payment estimate and identify separate actuarial assumptions.

## Analyze methodology and documentation

1. Explain the program-specific path from eligible diagnosis to condition category, hierarchy, interactions and segment-specific score. Compare models using the same population and appropriate versioned artifacts, identifying additions, removals and changed hierarchies from actual crosswalks rather than assumed examples. Quantify change only if supplied data and rules support it.
2. Define eligible encounter, provider, service-date and submission requirements from current applicable policy. A diagnosis must be supported by authentic documentation and coded to the supported specificity under the relevant coding rules. Consider date, author, authentication, active versus historical status and clinical context; do not treat an isolated lab, medication or old problem-list entry as a confirmed diagnosis.
3. Compare prior and current periods to create **review candidates**, accounting for claims lag, enrollment and incomplete records. Rx and lab signals can have multiple explanations; flag them for independent clinical review, never automatic recapture. Do not assume a past acute condition persists, or that a historical condition must be coded as active.
4. Plan clinician-led outreach around care needs and opportunity to review, not coefficient thresholds alone. Record source, missing evidence, status and disposition; avoid leading queries, cloned notes, retrospective invention or incentives for unsupported diagnoses. A clinician determines whether a condition exists; a qualified coder determines supported coding.
5. For audit readiness, sample source records against submitted codes, reconcile corrections and identify recurring documentation gaps. Escalate potential overcoding, unsupported diagnoses and material model or payment impacts to compliance, coding and actuarial teams. Separate observed issues from speculation and follow applicable correction and reporting processes.

## Output and limits

Return only valid JSON with the structure below. `review_candidates` are flags for independent clinical review, never automatic recapture or confirmed diagnoses. Do not claim a RADV result, regulatory compliance, submission, or revenue impact without actual verified evidence and authorized human review. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "assumptions": {
    "program": "...",
    "model_version": "...",
    "payment_year": "...",
    "collection_period": "...",
    "segment": "...",
    "data_cut": "..."
  },
  "source_register": [
    {
      "source": "...",
      "version": "...",
      "date": "..."
    }
  ],
  "methodology": {
    "evidence_rules": "...",
    "gap_identification": "...",
    "model_comparison": "..."
  },
  "review_candidates": [
    {
      "condition_category": "...",
      "signal_source": "...",
      "evidence": "...",
      "status": "...",
      "disposition": "..."
    }
  ],
  "review_priorities": ["..."],
  "owners": ["..."],
  "unresolved_risks": ["..."],
  "compliance_escalations": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Protect identifiable information and minimize extracts; a clinician determines whether a condition exists and a qualified coder determines supported coding.
