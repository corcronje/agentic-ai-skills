---
name: rwd-cohort-analysis
description: Implements or reviews claims or EHR cohort construction, adherence measures and survival analyses under a defined protocol. Use for operational code and data-quality checks; use pharmacoepidemiology for causal drug-study design and claims-analytics for general claims reporting.
---

# Real-world Data Cohort Analysis

Implement a supplied protocol, not a fictional cohort or implied causal finding. Verify installed library documentation before generating runnable code, and report whether it was actually executed.

## Define and validate inputs

- Obtain versioned enrollment, demographics, diagnoses, procedures, pharmacy and outcomes tables as applicable, with schemas, dates, source coverage and data extracts. Specify versioned, clinically reviewed ICD, procedure and drug code lists, coding era, normalization and exact versus prefix matching; do not fabricate codes.
- Specify eligible population, index event, baseline and washout windows, treatment groups, follow-up, outcomes and censoring in a written protocol. Validate patient keys and dates, duplicate or reversed claims, positive days supply, linkage and observation coverage. Report gaps and missing values rather than coding unknowns as zero.
- Merge enrollment intervals using a prespecified gap rule. For each candidate index date require coverage throughout the baseline window and at index, then check qualifying prior fills in that window. Choose the qualifying index by protocol; do not discard enrollment filters after merging. Report counts at every selection step without exposing small cells.

## Construct analyses

1. **Baseline and follow-up:** Build covariates from prespecified pre-index windows. Derive time at risk from index to the earliest applicable outcome, disenrollment, study end, death or other protocol-specified event. Define same-day events and competing risks explicitly. Do not require future minimum follow-up in a way that selects survivors.
2. **Adherence:** Define drug class, observation window and denominator, coverage before index, early refills/stockpiling, overlapping fills, switches, hospitalization and loss of coverage. PDC is unique covered days divided by eligible observed days; clip intervals to the window and return zero for eligible patients with no covered days. MPR sums eligible supply under its specified convention and can exceed one. Neither metric proves ingestion; thresholds require a specified measure and context.
3. **Adjustment:** For a specified comparative estimand, estimate propensity scores from justified baseline variables. Diagnose overlap, weighted or matched standardized differences, variance and effective sample size, with counts removed or unmatched. Flag zero-variance covariates rather than automatically declaring balance. Document missing-data handling, weight truncation and the resulting target population; do not treat balance as proof of no unmeasured confounding.
4. **Survival:** Produce Kaplan–Meier curves with risk counts and intervals when censoring assumptions are suitable; account for competing events if estimating cumulative incidence. Fit an appropriate Cox model when justified, with treatment included, matching or clustering accounted for, and suitable uncertainty for estimated weights, for example a bootstrap that refits the full procedure where feasible. Inspect Schoenfeld residual plots and time trends; a nonsignificant test does not prove proportional hazards. Consider time-varying effects or restricted mean survival time if appropriate.

## Validate and report

Test synthetic edge cases for enrollment gaps, washout boundaries, early refills, overlapping fills, no fills, event/censor ties and follow-up after observation ends. Then return only valid JSON with the keys shown below; include estimates and diagnostics only when actually computed, set `executed` honestly, and never expose small cells.

```json
{
  "cohort_flow": [
    {
      "step": "...",
      "count": 0
    }
  ],
  "definitions": {
    "index_event": "...",
    "baseline_window": "...",
    "washout": "...",
    "outcomes": ["..."],
    "censoring": "..."
  },
  "diagnostics": ["..."],
  "estimates": [
    {
      "name": "...",
      "value": null,
      "uncertainty": "...",
      "computed": false
    }
  ],
  "edge_case_tests": [
    {
      "case": "...",
      "result": "..."
    }
  ],
  "executed": false,
  "provenance": {
    "data_versions": {"...": "..."},
    "code_versions": {"...": "..."},
    "software_parameters_seeds": "..."
  },
  "limitations": ["..."],
  "review_required": ["statistical", "clinical", "privacy"]
}
```

Do not include explanations, commentary, or text outside the JSON. Use authorized secure storage and obtain the listed reviews before high-stakes interpretation.
