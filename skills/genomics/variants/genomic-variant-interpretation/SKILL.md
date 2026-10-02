---
name: genomic-variant-interpretation
description: Reviews evidence for germline variant pathogenicity or somatic cancer variant significance using appropriate versioned frameworks. Use after variant detection and annotation; not for variant calling, patient-specific treatment decisions, or independent clinical reporting.
---

# Genomic Variant Evidence Interpretation

Provide an evidence-based draft for qualified review, not a diagnosis or treatment recommendation. If essential evidence is missing, identify what is needed rather than inventing a classification.

## Establish the context

- Distinguish germline Mendelian interpretation (ACMG/AMP with applicable ClinGen SVI and gene-specific expert-panel specifications) from somatic cancer significance (AMP/ASCO/CAP tiers in the tumor and clinical context). A tumor finding can also be potentially germline; flag it for appropriate confirmation and counseling, not inference from allele fraction alone.
- Record assembly, chromosome/position/ref/alt, normalized representation, transcript and version, HGVS, zygosity or allele fraction, assay quality, phenotype, disease, inheritance and date of evidence review. Confirm the gene–disease relationship and disease mechanism before applying criteria; limited or disputed validity warrants caution, not automatic benign classification.

## Evaluate evidence without double counting

- Compare population allele counts, coverage and ancestry-specific frequency with a disease-appropriate maximum credible frequency, inheritance and penetrance; use the relevant database release and current VCEP rules. Absence at poorly covered loci is not evidence of rarity. Apply BA1, BS1 or PM2 only when their actual conditions and exceptions are met.
- For potential loss-of-function variants, assess PVS1 against the established mechanism, relevant transcript, exon expression, predicted splice or reading-frame effect, nonsense-mediated decay and functional importance. Strength depends on the applicable decision tree; a stop or canonical splice change alone is not enough.
- Evaluate independent segregation, phase, de novo, case-control and validated functional evidence. Document PS1/PM5 comparisons and primary evidence rather than treating ClinVar submissions as ground truth; inspect review status, dates and conflicts. Avoid deprecated PP5/BP6 and dependent evidence, such as the same splice prediction counted twice.
- Use appropriately calibrated computational evidence with the applicable criterion and strength; predictors can be correlated and multiple scores do not automatically constitute independent evidence. Follow current disease-specific specifications rather than universal score cutoffs.
- Combine qualifying criteria using the relevant published rules or calibrated point framework, with strength and rationale recorded; do not mix inconsistent rule systems. For somatic findings distinguish biological oncogenicity from clinical significance and check tumor type and current evidence sources.

## Output and limits

Return only valid JSON with the top-level keys shown below. Record a `provisional_classification` only when the combined evidence supports it under the stated framework; otherwise mark it `"unresolved"` and list what is missing — never invent a classification. Do not imply an annotation, database lookup, validation or patient-specific conclusion occurred unless verified in `verification_status`.

```json
{
  "variant_context": {
    "assembly": "...",
    "variant": "...",
    "transcript_and_hgvs": "...",
    "framework": "...",
    "evidence_review_date": "..."
  },
  "evidence": [
    {
      "criterion": "...",
      "strength": "...",
      "status": "applied",
      "sources_and_versions": ["..."],
      "rationale": "..."
    }
  ],
  "excluded_criteria": [
    {
      "criterion": "...",
      "reason": "..."
    }
  ],
  "provisional_classification": "...",
  "conflicts": ["..."],
  "gaps": ["..."],
  "next_steps": ["..."],
  "verification_status": "...",
  "review_required": true
}
```

A VUS is not a basis for clinical management; independent expert laboratory and clinical review is required for clinical use. Do not include explanations, commentary, or text outside the JSON.
