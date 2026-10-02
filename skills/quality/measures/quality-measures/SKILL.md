---
name: quality-measures
description: Implements reproducible quality-measure rates and care-gap calculations from a supplied measure specification and claims or clinical data. Use for measurement pipelines; use hedis-measure-specification to interpret HEDIS rules.
---

# Quality Measures Calculation

Implement the specified measure, not a generic approximation advertised as an official measure. For utilization or cost analysis outside a measure, use claims-analytics; for clinical risk prediction, use clinical-risk-prediction.

## Define inputs and contract

Obtain measure and submeasure ID, measurement year, reporting method, governing specification and updates, value-set/code releases, data cut and availability. Identify source schemas, event and member keys, enrollment benefits, adjustment/reversal handling, dates, units and provenance. Define permitted access and use pseudonymous member IDs. If a necessary rule or source is missing, stop that calculation or label it incomplete instead of filling in defaults.

## Implement

1. Normalize and reconcile source records, preserving lineage. Deduplicate at the measure's counting unit; retain separate qualifying events and clinical result status. Apply diagnosis and service windows exactly as specified and calculate age at the prescribed reference date, including birthday boundaries.
2. For each required enrollment benefit, clip qualifying spans to the specified period, union overlapping and adjacent intervals, then enumerate inclusive uncovered days including leading and trailing gaps. Apply the specified anchor, gap count, duration and special rules; do not assume one gap rule applies to all measures. Handle no spans and future-only spans explicitly.
3. Construct initial population, required/optional exclusions and exceptions in specified order. Build numerator from valid evidence and intersect it with the eligible denominator. Preserve member-level reasons, source events and unknowns. Keep each submeasure's logic, observation window and direction separate.
4. Calculate the specified rate using unique counting units; represent a zero denominator as undefined, not zero. Separate provisional care gaps from exclusions, unavailable data and confirmed numerator failures. For stratification, define attribution, dimensions and suppression of small cells; ensure subgroup totals reconcile where categories partition the population.
5. Produce SQL or Python only against supplied schema and dialect; parameterize values and versions. Do not use partial ICD prefixes, invented code sets, generic Charlson/LACE scores or fabricated thresholds as official measure logic. Count distinct events or member-time for utilization only when the measure specifies them.

## Verify and report

Test boundary ages and dates, multiple and nested enrollment spans, gaps at both ends, duplicate events, exclusions, missing sources, reversals, zero denominators and patients in several strata. Reconcile intermediate counts against reviewed fixtures and published examples when available.

Return only valid JSON with the structure below. Report `rate` only when the computation ran with complete inputs; a zero denominator yields `null`, not zero, and an incomplete calculation is labeled in `status` rather than filled with defaults. Never claim the computation ran or is NCQA-certified without evidence and qualified review. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "measure": {
    "id": "...",
    "submeasure": "...",
    "measurement_year": "...",
    "reporting_method": "...",
    "specification_version": "...",
    "value_set_release": "..."
  },
  "status": "...",
  "results": [
    {
      "stratum": "...",
      "initial_population": "...",
      "denominator": "...",
      "numerator": "...",
      "exclusions": "...",
      "rate": null
    }
  ],
  "care_gaps_provisional": [
    {
      "member_id": "...",
      "gap": "...",
      "reason": "..."
    }
  ],
  "source_coverage": "...",
  "run_settings": "...",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Care gaps remain provisional and member identifiers stay pseudonymous; qualified review is required before any reporting use.
