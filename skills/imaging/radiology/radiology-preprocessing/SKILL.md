---
name: radiology-preprocessing
description: Plans and implements preprocessing of structural MRI or CT volumes, including masks, registration, and intensity handling. Use after image conversion; not for DICOM privacy, study design, or diagnosis.
---

# Radiology Preprocessing

## Inspect before choosing operations

Identify modality, contrast, anatomy, downstream measurement, input and label volumes, reference space and tool versions. Inspect dimensions, spacing, affine, orientation, intensity units and header consistency; visually check left/right and artifacts. Keep originals and record checksums, software/container versions, commands, parameters and random seeds. Reorientation is not registration and cannot repair incorrect geometry.

## Choose a task-specific pipeline

1. For structural MRI, consider N4 bias correction with a suitable mask and parameters, brain extraction if needed, and intensity normalization appropriate to the task. Their order and mask choice depend on data and tools; inspect results rather than assuming one universally correct order. HD-BET or FSL BET are options, but verify the installed version's interface and model requirements. Pathology, pediatric anatomy and unusual fields of view can degrade masks.
2. Preserve CT Hounsfield-unit meaning: check scaling and use clinically or scientifically justified windows/clipping; do not apply MRI bias correction or arbitrary z-scoring as a universal CT rule. For MRI z-scoring, define the mask and treatment of zeros, ensure nonempty voxels and nonzero standard deviation, and record the computed statistics.
3. Choose native space for measurements sensitive to interpolation, a consistent subject baseline or within-subject template for longitudinal analysis, and an appropriate atlas for group analysis. Rigid transforms can align same-subject scans; affine or nonlinear registration may be justified for intersubject variation. Record moving/fixed images, transform direction and reference grid. Lesions or missing anatomy may require masking or a specialized approach.
4. Save transforms and compose them before a single resampling where feasible. Interpolate continuous images appropriately; use nearest-neighbor for discrete masks and labels. For ANTs, verify the specific transform direction and documented composition order: a typical moving-to-fixed affine-plus-warp application lists the warp before the affine. Do not reuse transforms for images in a different coordinate frame without validation.
5. Review before/after overlays, landmarks, brain boundaries, coverage and left/right orientation; inspect deformation fields for implausible warps and label integrity after resampling. Define QC failures and preserve them rather than silently producing a nominal output.

## Output and limits

Return only valid JSON with the top-level keys shown below. If commands are requested, check installed tool help and actual input paths before presenting version-specific syntax in `commands`, and keep `executed` false unless a command was actually run; report `qc_findings` only from inspected results.

```json
{
  "selected_steps": [
    {
      "step": "...",
      "tool": "...",
      "version": "...",
      "parameters": {}
    }
  ],
  "transforms": [
    {
      "moving": "...",
      "fixed": "...",
      "type": "...",
      "direction": "...",
      "file": "..."
    }
  ],
  "reference_space": "...",
  "interpolation": {
    "continuous_images": "...",
    "masks_and_labels": "..."
  },
  "qc_findings": ["..."],
  "failed_or_unprocessed_cases": ["..."],
  "commands": [
    {
      "command": "...",
      "executed": false
    }
  ],
  "execution_status": "...",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Expert review is required for downstream clinical use; preprocessing does not establish diagnostic suitability. Do not include explanations, commentary, or text outside the JSON.
