---
name: risk-adjustment
description: Implements versioned risk-adjustment mapping, hierarchy and score pipelines, including candidate documentation-gap screening. Use for calculation engineering; use risk-adjustment-strategy for methodology and program design.
---

# Risk Adjustment Pipeline

Implement a specified program's model using authoritative inputs; do not substitute illustrative coefficients or undocumented rules for a payment score.

## Define the model contract

Obtain program and population, payment year, diagnosis collection period, segment, model version(s), applicable blending and payment adjustments, and the source/version of crosswalks, hierarchies, coefficients, interactions and official software. Record eligibility, encounter and data-cut rules, diagnosis coding system/version, demographic attributes and source reconciliation. If a required artifact is unavailable, identify the gap and stop the affected score rather than defaulting to zero. Apply least-privilege controls and use pseudonymous IDs.

## Map, score and screen

1. Validate membership, dates, claim/encounter status and provider/setting eligibility using the program's dated rules; reconcile duplicates, corrections and voids. Retain rejected records and reasons. A short hardcoded provider list or generic face-to-face assertion is not a complete eligibility test.
2. Normalize diagnosis formatting without changing the underlying code; join exact codes to the correct period-specific crosswalk. Report invalid, unmapped, ambiguous and out-of-period codes separately. Retain diagnosis-to-category provenance and deduplicate categories per member without losing source records.
3. Resolve the full versioned hierarchy using the official rules, including overlapping or multi-level relationships. Evaluate model-defined interactions, demographic and eligibility segments only after the appropriate category resolution. Validate all coefficient joins and preserve components; an unknown segment or coefficient is an error, not a zero.
4. Apply model-specific normalization, blending and other adjustments only as specified, in the correct order. Label raw model scores, adjusted scores and payment projections separately; a payment estimate needs its own authoritative payment assumptions. For multiple models run each independently before any authorized blend.
5. Optional gap screening may compare prior diagnoses, medications or labs to current qualifying documentation using dated, reviewed rules. Treat these as hypotheses for clinician/coder review, never diagnoses or automatically submitted codes; account for alternate indications, result units and missing coverage.

## Verify and output

Test exact mapping, unmapped codes, hierarchy suppression, interaction eligibility, missing coefficients, segment selection, timing and blends against official reference cases or independently reviewed fixtures; reconcile to official software where available.

Return only valid JSON with the structure below. Report scores only when every required artifact resolved; a missing artifact, segment, or coefficient stops the affected score and is listed in `failures`, never defaulted to zero. Keep `raw_score`, `adjusted_score`, and `payment_projection` separate; set `payment_projection` to `null` without authoritative payment assumptions. Never state a score was run, audited, or payment-approved without evidence. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "model": {
    "program": "...",
    "version": "...",
    "segment": "...",
    "payment_year": "..."
  },
  "input_cut": "...",
  "artifact_versions": [
    {
      "artifact": "...",
      "version": "...",
      "checksum": "..."
    }
  ],
  "scores": [
    {
      "member_id": "...",
      "components": [
        {
          "category": "...",
          "coefficient": "...",
          "provenance": "..."
        }
      ],
      "raw_score": "...",
      "adjusted_score": "...",
      "payment_projection": null
    }
  ],
  "adjustments_applied": ["..."],
  "exclusions": ["..."],
  "failures": ["..."],
  "gap_screening_candidates": [
    {
      "member_id": "...",
      "hypothesis": "...",
      "evidence": "..."
    }
  ],
  "reconciliation": "...",
  "limitations": ["..."],
  "review_required": true
}
```

Gap-screening entries are hypotheses for clinician/coder review, never diagnoses or automatically submitted codes; use pseudonymous IDs throughout.
