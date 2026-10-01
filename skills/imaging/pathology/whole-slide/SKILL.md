---
name: digital-pathology
description: Plans whole-slide pathology image tiling, tissue masking, model features, and slide-level research analysis. Use for WSI workflows, not radiology volumes or diagnostic interpretation.
---

# Digital Pathology

## Specify slide and objective

Identify the question and output (tiles, embeddings, segmentation or slide prediction), specimen, stain, scanner, format and patient/slide IDs. Record slide and annotation versions, access permissions, scanner metadata, pixel spacing in both axes, pyramid dimensions and reader version. Treat slide labels, macro images and embedded metadata as potentially identifying; follow approved access and de-identification procedures.

## Build a reproducible pipeline

1. Inspect WSI readability, pyramid levels, orientation, resolution and artifacts using a version-pinned WSI reader such as OpenSlide or TIAToolbox. If microns per pixel (mpp) is absent or uncertain, obtain a reliable calibration; do not infer it from nominal magnification alone. For isotropic pixels, target-mpp/native-mpp is the downsampling factor; finer target resolution implies interpolation, not new detail.
2. Produce a low-resolution tissue mask, for example using thresholding, and inspect examples for pale tissue, folds, pen marks and background. Define minimum tissue fraction, exclusion criteria and handling of slide edges. Map mask and annotation coordinates explicitly between pyramid levels and baseline; verify overlays against the original slide.
3. Specify tile size, physical resolution, stride, overlap, coordinate origin, border policy and color conversion. Store each tile's slide ID, baseline coordinates and scale. Preserve spatial alignment between tile positions and outputs. Record failed reads and accepted/rejected tile counts.
4. Apply stain normalization only when justified; select its reference from training data, record method and parameters, and check that morphology and color are not distorted. Avoid fitting any normalization or data-driven selection on held-out patients.
5. For embeddings or segmentation, choose the exact model checkpoint and license, required scale, crop size, preprocessing and dependencies from its versioned documentation; do not assume different foundation models share a recipe. Record weights hash, inference mode, precision, hardware and seeds. Verify output shapes and sample tiles before full inference. Reduce batch size if memory is insufficient.
6. For slide-level prediction, choose a trained aggregation method such as mean pooling or multiple-instance learning; embeddings alone are not predictions. Split by patient before tiling, use appropriate site/external validation and report uncertainty and class balance. For public cohorts, follow the dataset's actual split and annotation conventions.
7. For remote batch processing, transmit only authorized pointers to protected storage, with least-privilege access, encryption and retention controls. Confirm model licensing, deployment version and capacity; never assume a cloud configuration is compliant.

## Output and limits

Return only valid JSON with the top-level keys shown below. Include `patient_level_evaluation` only if actually performed, and never claim an analysis was run without evidence — set `execution_status` from observed results only.

```json
{
  "input_manifest": {
    "slides": ["..."],
    "annotations": "...",
    "reader_and_versions": ["..."]
  },
  "conventions": {
    "target_mpp": "...",
    "pyramid_level_policy": "...",
    "coordinate_origin": "...",
    "tile_size_and_stride": "..."
  },
  "qc": {
    "tissue_mask_review": "...",
    "overlays_generated": false,
    "artifacts_noted": ["..."]
  },
  "counts": {
    "tiles_accepted": "...",
    "tiles_rejected": "...",
    "failed_reads": "..."
  },
  "model_settings": {
    "checkpoint_and_license": "...",
    "weights_hash": "...",
    "preprocessing": "...",
    "aggregation": "...",
    "seeds": ["..."]
  },
  "patient_level_evaluation": {
    "performed": false,
    "split_policy": "...",
    "metrics": {}
  },
  "execution_status": "...",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

A pathologist should review tissue selection and relevant outputs; research predictions are not diagnostic findings. Do not include explanations, commentary, or text outside the JSON.
