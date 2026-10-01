---
name: variant-calling
description: Designs germline or somatic short-read SNV and indel calling from FASTQ or aligned reads. Use for alignment, calling, joint genotyping and call filtering; use variant interpretation for clinical evidence classification.
---

# Short-Variant Calling

Define whether the goal is germline or tumor somatic calling, WGS or capture, sample/cohort size, read layout, tumor-normal pairing, assay and validated sensitivity targets. This workflow does not establish clinical validity.

## Prepare aligned reads

- Record sample and lane manifests, library/read groups, reference assembly and FASTA/dictionary/index checksums, target intervals and known-sites resources, tool/container versions and parameters. Ensure all BAM/CRAM, indexes, interval sets and VCF resources use compatible builds and contig names.
- Assess raw reads using the NGS QC workflow. If starting with FASTQ, align with a suitable short-read aligner such as BWA-MEM2, preserving sample, library, platform and read-group identity; coordinate-sort, mark duplicates using the assay's UMI strategy, index and inspect alignment metrics.
- Consider base-quality score recalibration only if validated, appropriate known-sites resources and sufficient data exist; record its use or omission. Limit analysis to capture targets with justified padding where appropriate.

## Choose caller and filtering

- For germline, HaplotypeCaller can produce a direct VCF for a single-sample analysis or a per-sample gVCF for later joint genotyping. For cohorts, import compatible gVCFs into GenomicsDB or an equivalent supported path and use GenotypeGVCFs; ordinary variant-only VCFs lack the reference-confidence information needed for that workflow.
- Select VQSR only when the variant count, quality, compatible training/truth resources and annotations support reliable modeling; cohort size alone is not a universal cutoff. Otherwise use separately configured SNP and indel hard filters, with thresholds validated for assay and application. Retain filtered calls and reasons; do not treat generic thresholds as clinical acceptance criteria.
- For somatic analysis, use Mutect2 with matched tumor-normal when available. For tumor-only, a suitable panel of normals and ancestry-matched germline resource can reduce artifacts but cannot replace a matched normal. Where supported and relevant, estimate contamination from suitable sites, model read-orientation artifacts and apply FilterMutectCalls using the corresponding outputs. Document limitations for low allele fractions, FFPE artifacts, copy number and clonal hematopoiesis.

## Output and limits

Return only valid JSON with the top-level keys shown below. Provide `commands` only when version-checked against the installed tools, and set `execution_status` to `"planned"` unless calling was actually run and observed — never claim calls were generated or verified otherwise.

```json
{
  "plan": {
    "analysis_type": "...",
    "assay": "...",
    "cohort": "...",
    "caller": "..."
  },
  "commands": ["..."],
  "expected_outputs": {
    "vcf_or_gvcf": "...",
    "indexes": ["..."]
  },
  "filters": [
    {
      "name": "...",
      "type": "...",
      "thresholds": "...",
      "rationale": "..."
    }
  ],
  "resources": {
    "reference": "...",
    "known_sites": ["..."],
    "intervals": "...",
    "tool_versions": ["..."]
  },
  "coverage_gaps": ["..."],
  "validation_criteria": ["..."],
  "execution_status": "planned",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Compare results with appropriate truth sets and orthogonal methods where required, protect genomic identifiers, and seek expert review. Do not include explanations, commentary, or text outside the JSON.
