---
name: cell-type-annotation
description: Guides annotation of single-cell transcriptomic data using reference labels, classifiers, and marker evidence. Use after preprocessing to assign or review cell identities; not for general single-cell preprocessing.
---

# Cell Type Annotation

Assign cell identities to preprocessed single-cell data using evidence appropriate to the tissue and species. Annotations are research interpretations, not confirmed diagnoses.

## Establish inputs

- Identify the species, tissue, assay, gene identifiers, data representation, sample identities, and existing clusters. Preserve raw counts and document any transformations.
- Choose a reference or classifier matched to the biological context and check its required gene identifiers and normalization. Do not normalize already transformed data a second time.
- If an appropriate reference is unavailable, use marker evidence to assign broad labels; leave poorly supported identities unresolved.

## Annotate and review

- Use reference transfer or a classifier when its reference covers the expected population. Review per-cell predictions and uncertainty rather than assuming a best match is correct.
- Inspect positive and negative marker patterns across clusters and samples. Compare automated labels with markers and flag disagreement, possible doublets, low-quality cells, and missing reference populations.
- Where evidence supports broad but not specific identities, retain a parent label. Use `Unknown` for unresolved cells rather than forcing a subtype. Majority voting can obscure rare or mixed populations, so retain unsmoothed labels for review.
- Check per-sample composition and batch effects. Composition alone does not establish an error or biological finding; investigate unexpected patterns in context.

## Output

Return only valid JSON with the top-level keys shown below. Include entries in `assigned_labels` only for annotations actually derived from the supplied data; use `"Unknown"` for unresolved cells rather than forcing a subtype. If code is requested, adapt it to the supplied data and installed tool versions in `code_notes`; do not assume unavailable inputs or execute downloads without approval.

```json
{
  "method": {
    "approach": "...",
    "reference": "...",
    "reference_version": "..."
  },
  "input_requirements": {
    "representation": "...",
    "gene_identifiers": "...",
    "normalization": "..."
  },
  "assigned_labels": [
    {
      "cluster_or_cell_group": "...",
      "label": "...",
      "uncertainty": "...",
      "marker_support": ["..."]
    }
  ],
  "disagreements_flagged": ["..."],
  "unresolved": ["..."],
  "limitations": ["..."],
  "code_notes": "...",
  "missing_inputs": ["..."],
  "execution_status": "...",
  "review_required": true
}
```

Annotations are research interpretations requiring human review, not confirmed diagnoses. Do not include explanations, commentary, or text outside the JSON.
