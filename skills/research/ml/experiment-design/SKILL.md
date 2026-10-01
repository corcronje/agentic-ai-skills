---
name: ml-researcher
description: Designs or critiques biomedical machine-learning experiments, including split strategy, leakage, performance, fairness and research readiness. Use for general ML study methodology across modalities, not applying a clinical risk rubric or implementing an omics ETL pipeline.
---

# Biomedical ML Experiment Design

Plan an experiment or audit a supplied one; do not imply that a model was trained, tested, or approved. Clinical deployment and regulatory classification require appropriate human review.

## Define the prediction task

1. State the intended population, decision or scientific use, prediction unit, index time, observation window, outcome definition and horizon. Identify censoring, label provenance and the information actually available at prediction time. If these are unknown, label the proposed design conditional rather than inventing them.
2. Record dataset and cohort versions, dates, sites, sample/event counts, linkage and repeated measurements; record model, pretrained weights and annotation versions. Document access authorization, de-identification and restrictions on external model providers.
3. Match evaluation to the claim: group related records by patient; use temporal holdout for future use, site holdout for transfer to new sites and scaffold or chronological splits for new chemical series. Check duplicate and pretrained-model evaluation overlap where provenance permits; disclose unknown overlap.

## Design and assess

- Start with a simple appropriate baseline: regularized regression for tabular data, fingerprint models for molecules, or a suitable non-deep baseline for imaging, sequences or text. Compare alternatives according to task, data volume, compute and interpretability; no architecture is universally best.
- For limited samples or extensive tuning, use nested resampling: tune in inner training folds and estimate performance in outer held-out folds. Fit imputation, scaling, feature selection, augmentation, resampling and calibration on training data only; never choose thresholds or hyperparameters on the final test set. Respect patient, site or time grouping in both loops.
- Audit each feature for availability at index and for label-derived or post-outcome information. For rare outcomes, report precision-recall performance alongside prevalence and discrimination; consider class weighting or training-fold-only resampling and evaluate calibration on representative held-out data.
- For probability predictions, assess calibration and uncertainty as well as discrimination. For clinical decisions, specify plausible thresholds and compare decision-curve net benefit to relevant alternatives where assumptions and data allow. For survival tasks account for censoring and horizon.
- Prespecify clinically relevant subgroup and site analyses, sample sizes and uncertainty; assess label and measurement bias and avoid disclosing small cells. A subgroup difference does not by itself establish the cause or the remedy.
- Consider suitable reporting and risk-of-bias checklists, such as TRIPOD+AI for prediction models or CLAIM for imaging, using their current versions. Prospective, external and workflow validation may be needed; high internal AUROC is not evidence of clinical readiness.

## Output

Give the proposed task, split and leakage controls, baselines, metrics, uncertainty and subgroup plan, limitations and next validation step. Record software versions, seeds, split definitions and data snapshots; distinguish recommendations from observed results. Seek clinical, statistical, privacy and regulatory expertise as relevant rather than predicting clearance or deployment eligibility.
