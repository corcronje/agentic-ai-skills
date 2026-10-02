---
name: multi-omics-pipeline
description: Implements or reviews multi-omics data harmonization, batch handling, factor modeling, enrichment and consensus clustering workflows. Use for concrete pipeline specifications or code; use multi-omics-integration to choose the overall statistical strategy.
---

# Multi-omics Pipeline Implementation

Build only the requested stages against supplied inputs. Do not present example data, package calls or output files as executed or validated. Verify current documentation for the exact installed versions before producing runnable code; do not assume an old API still applies.

## Input contract and provenance

- Obtain versioned assay matrices, sample metadata, species, genome/annotation release, identifier namespaces, per-layer units, orientation and missing-value encoding. Require sample IDs, assay-specific batches, phenotype/covariates and matching rules; distinguish training and test partitions when prediction is intended.
- Validate unique sample keys, matrix dimensions, ordering, numeric domains and mapping coverage. Reject unexpected duplicate sample IDs; preserve raw values and write an explicit mapping and exclusions audit rather than silently dropping records.
- Record input checksums, dataset and annotation releases, environment and package versions, configuration, seed, code revision and outputs. Use permitted access-controlled storage, minimize identifiers and avoid sending sensitive data to remote mapping services.

## Implement the requested stages

1. **Identifier mapping:** Map stable IDs through a versioned local table or a pinned annotation release; retain original IDs, unmapped entries and one-to-many mappings. Prespecify how ambiguous mappings or duplicate features are resolved; use an explicit ortholog resource for cross-species data.
2. **Per-view preparation and batch:** Apply assay-appropriate filtering and transformation, preserving counts where a count method requires them. Match batch labels and covariates to sample order; test for batch–biology confounding. Consider ComBat for suitable continuous data or ComBat-seq for suitable counts, after verifying the installed interface and design assumptions. Perfect confounding is not repairable by adjustment. In prediction, fit learned transformations only on training data and use a method capable of applying them to held-out samples; do not use test labels.
3. **Factors or clustering:** If requested, prepare views in the orientation required by the installed MOFA2 or mofapy2 version, explicitly align samples and represent missing views as supported by that version. Choose likelihoods for each input, seed and convergence criteria; store factor scores, loadings and variance explained. For consensus clustering, resample samples, count both co-sampling and co-clustering, and inspect stability across candidate cluster counts. Never treat unsampled pairs as established dissimilarities; ensure a valid zero-diagonal dissimilarity for distance-based diagnostics and do not select a cluster count from one metric alone.
4. **Enrichment:** For ORA use eligible measured features as background; for ranked enrichment define a signed statistic, resolve duplicate genes and ties, and use versioned species-matched gene sets. Specify test, size filters and multiple-testing correction; retain full result tables and mapping losses.

## Validation and output

Supply a reproducible plan or code with explicit input schemas and failure checks; test small synthetic fixtures covering sample misalignment, missing or duplicated IDs, confounded batches and relevant edge cases before real use. Then return only valid JSON with the top-level keys shown below. Report `diagnostics` and `results` fields only for stages actually executed — no fabricated results.

```json
{
  "plan": {
    "requested_stages": ["..."],
    "approach": "..."
  },
  "input_contract": {
    "assay_matrices": ["..."],
    "sample_metadata": "...",
    "identifier_namespaces": ["..."],
    "validation_checks": ["..."]
  },
  "stages": [
    {
      "stage": "...",
      "method": "...",
      "parameters": {},
      "status": "planned"
    }
  ],
  "provenance": {
    "input_checksums": ["..."],
    "annotation_releases": ["..."],
    "package_versions": ["..."],
    "seed": "...",
    "code_revision": "..."
  },
  "diagnostics": ["..."],
  "missingness": "...",
  "mapping_and_exclusions_audit": ["..."],
  "execution_status": "...",
  "limitations": ["..."],
  "review_required": true
}
```

Review method and downstream claims with a statistician and domain expert. Do not include explanations, commentary, or text outside the JSON.
