---
name: pharmacoepidemiology
description: Designs or critiques observational drug safety and effectiveness studies using target trials, active comparators and causal methods. Use for treatment-effect design and bias analysis; use rwd-cohort-analysis for implementation of an agreed cohort protocol.
---

# Pharmacoepidemiologic Study Design

Frame a drug comparison as an observational emulation of a target trial. A design or an adjusted association does not establish a causal or regulatory conclusion without its assumptions and expert review.

## Specify the target trial

1. Define population, indication, treatment strategies, comparator, eligibility, time zero, outcome, horizon, estimand and follow-up. Map each to observable claims, EHR or registry fields; record data source, extract date, versioned code lists and exposure/outcome validation evidence.
2. Consider an active comparator with a similar indication and treatment decision, and new initiators with observable pre-index enrollment and a clinically justified washout. These reduce some biases but do not guarantee exchangeability. If unavailable, explain an alternative and its limitations.
3. Align eligibility, assignment and follow-up at time zero. Do not assign treatment using future survival or future cumulative exposure. A landmark changes the target population; time-varying exposure or cloning and censoring may be needed for other strategies and grace periods.
4. Distinguish an initiation-policy effect from a sustained-treatment or per-protocol effect. Specify discontinuation, switching, death, loss of observation and competing events; consider inverse-probability-of-censoring weights when informative censoring is plausible and assumptions permit.

## Control and probe bias

- Draw a causal diagram or justify pre-treatment confounders, including disease severity, calendar time and healthcare utilization when relevant. Avoid routine adjustment for mediators or colliders. Specify missingness and measurement error, including dispensing versus ingestion and differential outcome ascertainment.
- Choose matching, inverse-probability weighting or stratification according to the estimand and overlap, not an automatic sample-size rule. Inspect propensity distributions, standardized differences and higher-order covariate balance, effective sample size and weight tails. A 0.1 standardized-difference reference can flag concern but is not proof of exchangeability. Trimming or truncation alters the target or introduces bias; prespecify and compare sensitivity analyses.
- If prior treatment affects time-varying confounders of later treatment and outcome, consider a marginal structural model with longitudinal treatment and censoring weights. Define numerator and denominator histories, positivity, cumulative weights, diagnostics and uncertainty; conventional covariate adjustment may block part of the effect.
- Assess sensitivity to unmeasured confounding using well-justified negative controls, quantitative bias analysis or an E-value when its scale and assumptions apply. A null control or E-value cannot prove the absence of bias.

## Output

Return only valid JSON with the keys shown below. Prespecify the protocol; a design or adjusted association is not a causal or regulatory conclusion.

```json
{
  "target_trial_table": [
    {
      "protocol_element": "...",
      "target_trial": "...",
      "emulation": "...",
      "data_fields": "..."
    }
  ],
  "cohort_timeline": "...",
  "estimand": "...",
  "comparator_rationale": "...",
  "covariates": ["..."],
  "diagnostics": ["..."],
  "sensitivity_analyses": ["..."],
  "unidentified_assumptions": ["..."],
  "provenance": {
    "data_source": "...",
    "extract_date": "...",
    "code_list_versions": {"...": "..."},
    "software_and_seeds": "..."
  },
  "missing_inputs": ["..."],
  "limitations": ["Restrict identifiable data and small-cell output."],
  "review_required": ["clinician", "epidemiologist", "biostatistician", "privacy/regulatory"]
}
```

Do not include explanations, commentary, or text outside the JSON.
