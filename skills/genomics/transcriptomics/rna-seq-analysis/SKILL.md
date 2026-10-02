---
name: rna-seq-analysis
description: Plans bulk RNA-seq quantification and differential expression using alignment- or transcript-based methods. Use for STAR, featureCounts, Salmon, tximport, and DESeq2; not single-cell processing or clinical biomarker validation.
---

# Bulk RNA-seq Analysis

Specify the biological question, organism, library design, replicates, read layout, strandedness, sample metadata and expected contrasts. Do not infer differential expression without data and an appropriate design.

## Select and validate quantification

- Record FASTQ/sample checksums, reference assembly, matching annotation and transcriptome/index versions, and software/container versions. Assess read quality, adapter content, mapping and contamination using the appropriate QC workflow.
- Choose genome alignment (for example STAR plus featureCounts) if coordinate alignments, splice inspection or related downstream analyses are needed; choose transcript quantification (for example Salmon) where suitable for the question and reference. Two-pass alignment and bias models are options to validate, not universal requirements.
- Confirm strandedness from library documentation and empirical evidence such as RSeQC or Salmon library-type diagnostics; map the result to the chosen tool's strand and paired-end settings. Use a matching gene annotation and count fragments rather than accidentally counting mates twice.
- Inspect mapping/assignment, gene body coverage, rRNA and sample-level distributions where available. Investigate outliers against assay-specific criteria rather than automatically dropping samples at arbitrary read or mapping cutoffs.

## Model differential expression

- Check sample-to-metadata order and unique identifiers, biological replicates and the design matrix rank. Include relevant batch or pairing terms when estimable; if batch and condition are perfectly confounded, their effects cannot be separated.
- For direct gene counts, fit DESeq2 to raw integer counts, not TPM, FPKM or normalized counts. For Salmon, construct a version-matched transcript-to-gene map and import through tximport and the DESeq2 tximport constructor so its length adjustments are retained; do not manually round estimated counts into a simple count matrix.
- Apply a documented, design-aware low-count filter; choose an explicit contrast and multiple-testing adjustment. Use an appropriate supported log-fold-change shrinkage method for the coefficient or contrast and tool version. Examine dispersion, sample relationships and model diagnostics; effect sizes and uncertainty matter alongside adjusted p-values.

## Output and limits

Return only valid JSON with the top-level keys shown below. Populate `results` only with effect estimates, uncertainty and adjusted p-values that were actually computed; never infer differential expression without data and an appropriate design.

```json
{
  "manifest": {
    "counts_source": "...",
    "sample_metadata": "...",
    "gene_identifiers": "..."
  },
  "design": {
    "formula": "...",
    "contrast": "...",
    "batch_or_pairing_terms": ["..."]
  },
  "qc_flags": ["..."],
  "versions": {
    "reference_and_annotation": "...",
    "tools": ["..."]
  },
  "parameters": {
    "strandedness": "...",
    "low_count_filter": "...",
    "shrinkage_method": "...",
    "multiple_testing": "..."
  },
  "results": [
    {
      "gene": "...",
      "log2_fold_change": "...",
      "uncertainty": "...",
      "adjusted_p_value": "..."
    }
  ],
  "execution_status": "...",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Do not present research associations as clinically validated biomarkers; protect participant metadata and require domain and statistical review. Do not include explanations, commentary, or text outside the JSON.
