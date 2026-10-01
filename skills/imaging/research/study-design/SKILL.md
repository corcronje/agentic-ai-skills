---
name: imaging-study-design
description: Designs or critiques imaging studies, biomarker choices, radiomics, and multisite analyses. Use for study-level reasoning, not individual patient decisions or image-processing execution.
---

# Imaging Study Design

## Define the decision

Specify population, indication, clinical or research question, endpoint, time horizon, comparator, unit of analysis and intended use. Identify available modality, contrast, acquisition protocols, sample size and outcome events; label missing information and avoid assuming a surrogate endpoint is validated. Select candidate biomarkers on biological relevance, measurement reliability, feasibility and evidence in the intended population.

## Select measurement and analysis

- Match space to endpoint: native or carefully constructed within-subject space may preserve lesion shape, texture or longitudinal change; a common template may support group voxelwise comparisons. Cross-modal alignment to subject anatomy can support multimodal analyses. Justify registration, interpolation and smoothing instead of treating any ordering as universal.
- For longitudinal studies, prespecify timepoints, missingness and a consistent baseline or unbiased within-subject template; assess registration bias and retain native measurements where appropriate. For fMRI and diffusion, plan modality-specific motion, distortion and other corrections according to acquisition and outcome rather than applying a generic structural pipeline.
- For radiomics, standardize acquisition and reconstruction as feasible; specify segmentation protocol, voxel resampling, intensity discretization and feature definitions. Evaluate test-retest and inter/intra-reader stability in representative data; define a justified reliability criterion and uncertainty rather than a universal ICC cutoff. Document IBSI-aligned definitions and software settings without asserting compliance without validation.
- Plan sample size for the actual endpoint, anticipated effect, event rate, clustering and model complexity. Split by patient and, where appropriate, site or time. Fit feature selection, normalization and harmonization within training folds only; reserve external data for independent validation. Evaluate calibration as well as discrimination when prediction is intended. A fixed events-per-variable rule does not establish adequacy.
- For multisite work, document scanner, coil, protocol and software; use phantoms or traveling subjects when feasible and prespecify image QC and exclusions. Consider site effects or ComBat only when design supports them; if site and outcome are confounded, harmonization cannot recover the missing contrast. Specify how unseen sites will be handled.

## Governance and review

Plan consent, access control, DICOM confidentiality, pixel annotations, reports, facial reconstruction and release QC with privacy specialists. Prespecify reader training, disagreement adjudication, statistical model, sensitivity analyses and missing-data strategy. Seek imaging, statistical and clinical expert review, particularly for a primary or surrogate endpoint.

## Output and limits

Return only valid JSON with the top-level keys shown below. This skill delivers a design, not results: do not promise clinical benefit, regulatory acceptance or analysis results, and record all unvalidated assumptions explicitly.

```json
{
  "study_plan": {
    "question": "...",
    "population": "...",
    "endpoint": "...",
    "measurement_rationale": "...",
    "unit_of_analysis": "..."
  },
  "protocols_and_datasets": [
    {
      "item": "...",
      "version": "..."
    }
  ],
  "qc_plan": ["..."],
  "validation_plan": {
    "splits": "...",
    "external_validation": "...",
    "calibration_and_discrimination": "..."
  },
  "governance": {
    "privacy_and_consent": "...",
    "reader_and_adjudication_plan": "..."
  },
  "assumptions": ["..."],
  "risks": ["..."],
  "open_decisions": ["..."],
  "evidence_sources": ["..."],
  "uncertainty": "...",
  "missing_information": ["..."],
  "review_required": true
}
```

Imaging, statistical and clinical expert review is required, particularly for a primary or surrogate endpoint. Do not include explanations, commentary, or text outside the JSON.
