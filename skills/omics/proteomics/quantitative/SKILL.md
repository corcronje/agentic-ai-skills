---
name: quantitative-proteomics
description: Plans and critiques quantitative mass-spectrometry proteomics, from LFQ, DIA or TMT design through QC, missingness and differential abundance. Use for a proteomic assay; use multi-omics-integration for cross-assay fusion and biomarker-discovery for independent clinical biomarker validation.
---

# Quantitative Proteomics

Select methods based on assay design and evidence, not fixed sample-size or fold-change rules. Treat discovery results as research hypotheses, not clinical biomarkers.

## Plan acquisition

- Specify specimen, biological question, groups, pairing, number of independent biological replicates, expected effect and variance, processing batches, available material and budget. Estimate precision or power from suitable pilot data when available; flag inadequate replication rather than promising a universal minimum.
- Compare label-free quantification (LFQ) and data-independent acquisition (DIA) for separate runs with TMT multiplexing for relative quantification across channels. Their coverage, missingness, throughput and cost depend on the protocol and instrument. For targeted validation consider PRM or SRM/MRM with appropriate standards.
- Randomize and balance conditions and covariates across runs or TMT plexes; include pooled bridge and QC samples where cross-plex comparison is intended. Identify sample prep, digestion, instrument, search database and software versions, protein inference and identification FDR procedures.

## QC and preprocessing

1. Inspect identification rates, contaminant and decoy flags, replicate variability, intensity distributions, run order, missingness and sample relationships against assay-specific QC criteria. Investigate outliers and technical failures; do not impose universal ID counts or CV thresholds.
2. Use a documented protein/peptide filtering policy reflecting identification confidence and assay design. Inspect missingness by sample, abundance and condition before filtering or imputation. Missing values may be censored, random or mixed; a pattern alone cannot prove the mechanism.
3. Use an appropriate log transformation and normalization, checking their order and assumptions for the chosen workflow. Median centering assumes most signal is not globally shifted; quantile normalization can erase real distribution differences. For expected global changes consider validated external standards. For TMT assess loading, channel effects and bridge-based cross-plex scaling with a documented method.
4. Prefer a method that handles missingness explicitly when feasible; if imputing, compare justified low-abundance/censoring methods such as QRILC or MinProb with suitable alternatives such as kNN, and report sensitivity to parameters and no-imputation analysis. Avoid forcing one imputation scheme on all missingness or treating imputed values as observed.
5. In TMT MS2, co-isolation may compress ratios; evaluate interference and standards or appropriate acquisition strategies such as SPS-MS3. Do not apply a universal correction factor. In phosphoproteomics consider site localization and total-protein abundance, if measured.

## Model and interpret

Use an assay-appropriate differential abundance model such as limma or DEqMS when their assumptions fit; include condition, identifiable batch and relevant covariates, with pairing or repeated-measures structure where needed. Define contrasts and multiple-testing correction in advance, report effect estimates and intervals as well as adjusted significance, and justify any practical effect threshold. Validate candidates in independent specimens and, where needed, by orthogonal assays.

## Output

Report acquisition and randomization, QC exclusions, missingness, normalization, model and sensitivity results or plan, with software/configuration versions, reference database release, seeds and data provenance. Preserve access controls for human samples and involve a proteomics and statistical expert before biological or clinical claims; never imply analysis has run without evidence.
