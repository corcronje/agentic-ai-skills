---
name: multi-omics-integration
description: Chooses and critiques statistical integration of multiple omics layers, including fusion, missing views, batch effects and biological interpretation. Use for integration strategy; use multi-omics-pipeline for implementation and quantitative-proteomics for a single proteomic assay.
---

# Multi-omics Integration Strategy

Choose a design for a defined biological or predictive question, not a method from arbitrary sample-size cutoffs. No integrated association alone establishes a mechanism or clinical utility.

## Establish feasibility

1. Specify the population, outcome or discovery question, analysis unit and whether samples are truly matched by person, specimen and time. Inventory versioned input matrices, feature and reference annotations, assays, sample counts, event counts, overlap and per-view missingness. Verify identifier mappings and consent, access and privacy constraints.
2. Diagram each layer's batch, site and processing variables against biology, sampling and missingness. Perfect confounding of batch and phenotype prevents separate identification: neither correction nor adding a covariate recovers the missing contrast. Report the limitation and seek additional balanced data.
3. Decide whether the goal is shared factors, subtype discovery, prediction, or convergence of separate evidence. Identify appropriate single-layer comparators and an independent validation set or resampling scheme.

## Select and validate fusion

| Approach | Candidate use | Main checks |
| --- | --- | --- |
| Early: concatenate normalized blocks | Matched samples and a question involving cross-layer features | Scale within views; consider block weights and dimensionality; fit feature selection and scaling within training splits. |
| Intermediate: shared factors, sparse subtypes or similarity networks | Latent structure or subtype discovery in heterogeneous views | Consider MOFA+, iCluster+ or SNF according to data type and objective; check version-specific missing-view support, convergence, factor/cluster stability and sensitivity to tuning. A shared factor is not proof of shared causation. |
| Late: combine per-view results or predictions | Separate models or limited overlap | Predictions can be combined only for subjects with the required predictions, or with an explicitly validated missing-view strategy. For disjoint cohorts, combine compatible summary evidence, not individual-level predictions or interactions. Train a stacker on out-of-fold predictions. |

- No overlap percentage guarantees validity. Compare complete-case selection with a method that explicitly accommodates missing views when justified; describe missingness mechanisms and assess sensitivity. Do not silently impute entire modalities or assume missingness is random.
- Normalize each assay with an appropriate method; assess technical and biological effects before and after any correction. Batch labels may differ by assay. Protect relevant biological covariates only when identifiable and available at application time; never use test outcomes to correct test data. If a method cannot apply a training-fitted transformation to an unseen batch, plan a leakage-free alternative or explicitly limit the claim.
- For prediction, fit all learned integration, correction and tuning inside training folds, including out-of-fold stacking and calibration when probabilities are combined. For discovery, evaluate stability under resampling and examine associations with technical factors; compare against each single view.

## Interpret and report

Map features with versioned species-appropriate identifiers and retain ambiguous mappings. Use a measured, eligible feature universe for over-representation analysis; use a justified signed ranking for ranked enrichment. For integrated factors or multi-layer evidence, distinguish integrated from single-layer enrichment, report gene-set database version, mapping coverage and multiplicity correction.

Output only valid JSON with the top-level keys shown below. This skill selects a strategy; it does not execute it — record fusion, enrichment or validation outcomes only if actually computed, otherwise leave them in `open_questions`.

```json
{
  "strategy": {
    "fusion_approach": "...",
    "methods": ["..."],
    "rationale": "..."
  },
  "sample_overlap": {
    "matched_samples": "...",
    "per_view_missingness": "...",
    "missingness_mechanism_notes": "..."
  },
  "preprocessing_and_batch_assumptions": ["..."],
  "missing_data_plan": "...",
  "validation_plan": {
    "scheme": "...",
    "single_layer_baselines": ["..."],
    "leakage_controls": ["..."]
  },
  "enrichment_plan": {
    "feature_universe": "...",
    "gene_set_database_version": "...",
    "mapping_coverage": "...",
    "limits": ["..."]
  },
  "provenance": {
    "software_versions": ["..."],
    "parameters": {},
    "seeds": ["..."],
    "data_versions": ["..."]
  },
  "open_questions": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Involve assay, statistical and clinical specialists before high-stakes use. Do not include explanations, commentary, or text outside the JSON.
