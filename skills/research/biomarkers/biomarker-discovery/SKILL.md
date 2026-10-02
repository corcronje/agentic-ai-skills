---
name: biomarker-discovery
description: Plans discovery and validation of diagnostic, prognostic, or treatment-predictive biomarkers. Use for study design, feature selection, leakage prevention, and evidence assessment; not for patient-specific risk classification.
---

# Biomarker Discovery and Validation

Use this skill to assess a proposed biomarker study, not to make a diagnosis or select treatment for an individual. Involve appropriate clinical, laboratory, and statistical specialists before clinical use.

## Define the intended use

- Identify the target population, measurement, time of use, outcome, and decision the marker is intended to inform.
- Distinguish diagnosis of a current condition, prognosis regardless of treatment, and prediction of differential treatment benefit. A predictive claim needs a suitable treatment comparison and an assessment of treatment-by-marker interaction; response in one arm alone is insufficient.
- Record the number of participants and outcome events, sites, sampling design, missingness, assay characteristics, and relevant follow-up. State which inputs are unavailable.

## Design and evaluate

- Select features and tune models using training data only. Fit imputation, normalization, dimensionality reduction, and other learned preprocessing within each training split; apply the fitted transformations to its held-out data.
- Keep repeated samples from the same participant together. Consider site, batch, and time-based validation where relevant; identify confounding when case status and site or batch coincide.
- Reserve independent data for evaluation. Use nested resampling when tuning and estimating internal performance on the same development dataset. Lock the model and any decision threshold before independent external validation.
- Choose metrics for the intended use: diagnostic sensitivity and specificity at a prespecified threshold, prognostic discrimination and calibration at relevant time horizons, or treatment-effect differences and interaction estimates for predictive markers. Include uncertainty intervals and account for censoring where applicable.
- Interpret predictive values in light of the intended population's prevalence and sampling design. Evaluate analytical reproducibility and clinical utility separately from statistical association.

## Output

Return only valid JSON with the keys shown below. Label internal results as internal; do not claim independent or clinical validation without supporting evidence.

```json
{
  "intended_use": {
    "population": "...",
    "measurement": "...",
    "time_of_use": "...",
    "outcome": "...",
    "claim_type": "..."
  },
  "proposed_design": "...",
  "metrics": ["..."],
  "leakage_and_bias_risks": ["..."],
  "missing_inputs": ["..."],
  "validation_status": "internal",
  "next_validation_step": "...",
  "limitations": ["Not for patient-specific diagnosis or treatment selection."],
  "review_required": ["clinical", "laboratory", "statistical"]
}
```

Do not include explanations, commentary, or text outside the JSON.
