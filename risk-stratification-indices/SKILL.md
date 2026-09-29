---
name: risk-stratification-indices
description: Selects or interprets established comorbidity and readmission indices such as Charlson, Elixhauser and LACE, including documented social-context measures. Use for population risk-adjustment methods or a specified score, not individual triage, treatment or payment coding.
---

# Risk Stratification Indices

Select an index for the intended outcome and setting; a comorbidity score is not automatically an individual probability, clinical decision or payment adjustment. For a supplied clinical rubric rather than a named index, use clinical-risk-prediction.

## Select and define

1. Identify outcome, population, setting, prediction time, lookback, data source and intended use. Consider LACE for applicable post-discharge readmission/death models, Charlson for comorbidity burden and mortality risk adjustment, or an appropriate Elixhauser measure for administrative comorbidity adjustment. Their suitability depends on local validation, outcome and implementation; none is exclusive to a single outcome.
2. Specify the exact published index, version, coding algorithm and weights, code-system release, lookback window and required inputs. LACE combines length of stay, admission acuity, comorbidity and prior emergency visits; verify the exact version's scoring table rather than guessing acuity points or risk tiers. Charlson variants can differ in age adjustment, disease weights and hierarchy; Elixhauser may be represented as individual comorbidities or with outcome-specific weights.
3. If calculating, show the selected version, documented component evidence, applicable hierarchy and arithmetic. Flag missing, ambiguous or conflicting inputs and do not assign a total or tier that requires assumptions. Do not convert a score into a probability without an applicable validated model and population.

## Social context and validation

- ICD-10-CM social-needs Z-codes capture documented information, not the absence of an unmet need. Check the code release and provenance; do not treat every code as equally predictive or as a fixed numerical weight.
- Area Deprivation Index is an area-level measure: specify release, geography and national or state ranking, and avoid treating neighborhood rank as an individual's circumstance. Collect only authorized data and examine missingness, measurement bias, model calibration and performance across relevant populations.
- Combining indices or adding social factors creates a new model unless a validated specification is supplied. Avoid invented cutoffs, additive weights or automatic outreach intensity; assess benefit, fairness and potential resource-allocation harms with affected communities and human oversight.

## Output

Provide the proposed index and rationale, exact version, inputs and score if supportable, missingness, intended population and limits. For implementation preserve data/code versions, mapping and calculation provenance, and test known cases against the authoritative specification. Protect identifiable and small-cell data; involve clinical, statistical and privacy experts, and payment specialists for reimbursement uses.
