---
name: hedis-measure-specification
description: Interprets an identified HEDIS measure's official specification, enrollment, exclusions and reporting requirements. Use for specification reasoning; use quality-measures to implement a documented calculation.
---

# HEDIS Measure Specification

Translate the supplied authoritative measure specification into an auditable decision plan; do not substitute generic HEDIS rules for the named measure.

## Establish authority and scope

Identify measure and submeasure, measurement year, product line, reporting method (administrative, hybrid, ECDS, or as specified), population and applicable NCQA technical specification, updates, value-set release and supplemental-data rules. Request the licensed source or relevant excerpts if unavailable. Record exact sections and effective dates; do not invent criteria or reproduce large proprietary excerpts.

## Interpret the measure

1. Define the measurement and lookback windows, age reference date, qualifying events, benefit requirements and unit of counting. Distinguish initial population from the final eligible denominator.
2. Specify continuous enrollment independently for each required benefit: window, anchor date if any, permitted gap count and duration, and special cases. Merge overlapping or adjacent qualifying spans before evaluating gaps; do not assume a universal 45-day rule or year-end anchor.
3. List each required and optional exclusion and exception, evidence and timing, and order of application exactly as specified. Do not generalize hospice, death, frailty or other exclusions across measures. Identify unresolved data or ambiguous criteria rather than deciding eligibility.
4. Specify numerator events, source restrictions, date windows, code-system/value-set versions, result thresholds and any inverse-rate direction. Keep testing and outcome submeasures separate. Describe the approved reporting method and supplemental-data validation rather than assuming a source hierarchy.
5. Define count and rate calculation, stratification, missing data, duplicate treatment and zero denominator. Maintain member-level evidence and reconciliation for audit. Care gaps are provisional until eligibility, exclusions and complete evidence are evaluated.
6. If prioritizing outreach or Star Ratings, distinguish clinical outreach from the measure result. Use verified applicable rating year, measure weights, cut points and published rules; percentile ranks alone do not establish a star rating. Avoid inferring urgency or assigning a treatment from a score.

## Output and limits

Return only valid JSON with the structure below. Each `criterion_evidence_table` entry cites the exact specification section and effective date; mark ambiguous or unresolved criteria as `"unknown"` in `status` rather than deciding eligibility. Do not reproduce large proprietary excerpts, invent criteria, or claim certification or results without execution and review. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "measure": {
    "id": "...",
    "submeasure": "...",
    "measurement_year": "...",
    "product_line": "...",
    "reporting_method": "...",
    "specification_version": "...",
    "value_set_release": "..."
  },
  "criterion_evidence_table": [
    {
      "criterion": "...",
      "citation": "...",
      "effective_date": "...",
      "required_evidence": "...",
      "status": "..."
    }
  ],
  "calculation_plan": {
    "denominator": "...",
    "numerator": "...",
    "exclusions": ["..."],
    "enrollment_rules": "...",
    "stratification": "..."
  },
  "edge_cases_for_review": ["..."],
  "uncertainty": ["..."],
  "missing_inputs": ["..."],
  "source_provenance": ["..."],
  "review_required": true
}
```

Escalate interpretation, clinical outreach, and any official submission to qualified measure, clinical, and audit personnel; protect member-level information.
