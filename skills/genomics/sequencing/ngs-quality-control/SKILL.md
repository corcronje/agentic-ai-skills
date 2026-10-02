---
name: ngs-quality-control
description: Plans and interprets raw-read, alignment, and coverage QC for short-read sequencing. Use for FastQC, trimming, sample-level mapping and depth assessment; not for variant calling or single-cell expression analysis.
---

# Short-Read NGS Quality Control

Assess data quality against assay-specific acceptance criteria; a FastQC warning or a universal coverage cutoff is not a diagnosis of failure.

## Establish inputs

- Record assay and library type, species, read layout, lane/sample identities, platform, expected adapters and UMIs, FASTQ encoding, reference assembly and version, and any target and bait intervals. Confirm mate pairing and use checksums and sample manifests; protect identifiers and sequencing data.
- For BAM/CRAM, confirm coordinate sorting, indexes, read groups, reference and sequence dictionary compatibility. Capture interval versions, contig naming and coordinate conventions; Picard hybrid-selection metrics require sequence-dictionary-matched interval lists, not raw BEDs.

## Assess in stages

1. Run per-lane/per-mate FastQC or equivalent on raw reads before merging. Review base-quality profiles, adapter/overrepresented sequences, GC distribution, sequence length and duplication in the context of library design; early sequence bias, for example, can be protocol-specific.
2. Trim adapters or low-quality tails only when appropriate. Select fastp or another tool and parameters for the chemistry and paired/single layout; preserve UMIs and report discarded reads. Compare raw and post-trim reports to detect over-trimming. Do not equate exact-sequence FASTQ deduplication with alignment-based duplicate marking.
3. If alignments exist, collect samtools flagstat/stats and appropriate Picard alignment, insert-size and duplicate metrics. Duplicate flags reflect prior processing; distinguish PCR, optical and UMI-aware handling. Investigate contamination or sample swaps with suitable independent tools when warranted.
4. For WGS, measure genome depth and breadth; for capture panels/WES, measure on-target coverage and uniformity using versioned bait/target intervals. Use mosdepth and/or Picard WGS or hybrid-selection metrics with documented mapping/base-quality, duplicate and overlap policies. Report the fraction of **bases** at or above a depth separately from per-target mean-depth distributions; they are not interchangeable. High mean depth does not establish uniform coverage.
5. Aggregate tool outputs with MultiQC and retain per-sample details. Compare with prespecified, validated assay and project thresholds rather than treating example thresholds as universal.

## Output and limits

Return only valid JSON with the top-level keys shown below. Populate `qc_findings` metric values only from actual tool results — never claim a report or QC pass without them — and provide `commands` only for supplied inputs and verified tool versions.

```json
{
  "inputs": {
    "assay_and_library": "...",
    "samples": ["..."],
    "reference": "...",
    "intervals": "..."
  },
  "qc_findings": [
    {
      "sample_or_lane": "...",
      "stage": "...",
      "metric": "...",
      "value": "...",
      "denominator": "...",
      "status": "..."
    }
  ],
  "thresholds": [
    {
      "metric": "...",
      "threshold": "...",
      "provenance": "..."
    }
  ],
  "warnings": ["..."],
  "exclusions": ["..."],
  "versions": {
    "reference": "...",
    "tools": ["..."]
  },
  "parameters": {},
  "commands": ["..."],
  "execution_status": "...",
  "missing_inputs": ["..."],
  "next_steps": ["..."],
  "review_required": true
}
```

Human review is required before consequential use. Do not include explanations, commentary, or text outside the JSON.
