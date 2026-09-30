---
name: scrna-seq-pipeline
description: Plans preprocessing, integration, clustering, and exploratory expression analysis of single-cell RNA-seq counts. Use for Scanpy or related count-matrix workflows; use cell-type-annotation for identity assignment and trajectory-analysis for lineage inference.
---

# Single-Cell RNA-seq Processing

Define species, tissue, assay, sample/donor and condition, count-matrix format, gene identifiers and experimental question. Preserve sample identity and distinguish independent biological replicates from cells.

## Load and quality-control

- Accept 10x matrices/HDF5 or AnnData only after confirming matrix orientation, count versus normalized state, unique cell barcodes across samples and gene identifiers. Record assembly, annotation, source checksums, software versions and seed; retain a raw integer-count layer before transformation.
- Inspect per-sample distributions of genes, total counts, mitochondrial fraction and other relevant QC metrics; identify mitochondrial genes from the species and annotation, not an assumed prefix alone. Choose dataset-specific filters, record exclusions, and consider ambient RNA and doublets using tools appropriate to the assay. High gene counts or mitochondrial fraction are flags, not proof.
- Normalize and log-transform as appropriate for exploratory analysis, preserving full-gene expression separately from counts. Select highly variable genes using a method matched to its required data representation (for example log-normalized versus raw counts). Do not silently overwrite the counts needed by later models.

## Build and assess the representation

- Compute PCA on a documented feature set, then neighbors, UMAP and Leiden or comparable clustering; choose dimensions, graph parameters and resolution based on diagnostics and stability. Retain the complete gene set for marker inspection even if the graph uses HVGs.
- Integrate only when justified: Harmony adjusts a PCA representation; scVI models raw counts with specified covariates. Check installed-version requirements and avoid correcting away the biology of interest, especially if batch and condition are confounded. Compare unintegrated and integrated structure, sample mixing and preserved cell-state markers.
- Use cluster marker comparisons for exploratory description, not independent evidence of a clinical phenotype. Delegate cell identity review to cell-type-annotation. For condition-level differential expression, use donor-aware pseudobulk or another design that models biological replication; cell-wise tests treating cells as independent can inflate significance.

## Output and limits

Report retained/excluded cells by sample, filtering criteria, matrix layers, reference and software versions, integration decisions, random seeds, graph and clustering settings, and diagnostic plots or result paths only if generated. Assess sensitivity to filters and parameters, protect participant-linked data, and seek scientific review; clusters and UMAP distances do not establish cell identity, lineage or causation.
