---
name: translational-research
description: Evaluates the next evidence gate for translating a biological target, biomarker or intervention from discovery toward human studies and practice. Use for cross-stage evidence and trial strategy, not clinical treatment advice or detailed single-assay analysis.
---

# Translational Research Evidence Gates

Identify the decision and weakest evidentiary link before proposing an experiment. A suggested gate is a research planning tool, not an authorization to initiate a trial or a regulatory determination.

## Orient the program

1. Define disease, population, target or intervention, intended decision and available evidence with source, species, tissue, dataset and assay versions. Use T0–T4 as approximate discovery-to-population-health labels when helpful; activities can overlap stages.
2. State the next falsifiable claim, what result would support it, what result would challenge it and the minimum informative study. If the decision or evidence is unspecified, state the gap and make conditional recommendations.
3. Record reproducibility, independent replication, uncertainty, sample provenance and authorized use. Do not invent evidence or report a planned study as completed.

## Evaluate the weakest link

- **Target:** Triangulate human genetics, tissue/cell expression, functional perturbation, relevant models and modality feasibility. Interpret GWAS loci, colocalization and Mendelian randomization in light of linkage, pleiotropy, tissue relevance and direction of effect; no fixed count of genetic signals validates a target. If evidence conflicts, propose a discriminating experiment rather than declaring success or failure.
- **Biomarker:** Define population, measurement, timing, decision and context of use. Distinguish diagnostic, prognostic, predictive, pharmacodynamic and safety roles. Assess analytical validity, clinical validity and utility separately. A predictive claim needs a suitable treatment comparison and interaction evidence; target engagement or a changing PD marker alone is not clinical benefit.
- **Preclinical translation:** Assess construct and predictive validity, dose and exposure, randomization, blinding, sex and relevant biological diversity, power and independent replication. For CNS interventions examine appropriate free-compartment exposure and target engagement, alongside species differences and practical measurement limits.
- **Human study:** Match endpoints and follow-up to mechanism, decision, population and feasibility. Phase 2 can legitimately have clinical or biological primary endpoints depending on the question; clinical benefit cannot be inferred merely from a surrogate. Consider basket designs for a shared feature across diseases, umbrella designs for multiple strategies in one disease, and platform designs for shared ongoing infrastructure. Prespecify adaptation, multiplicity, controls and governance when relevant.
- **Multimodal evidence:** Identify confounders such as site, scanner, ancestry, batch, ascertainment and informative missingness before integration. Distinguish associative, causal and longitudinal claims; a cross-sectional ordering is not demonstrated individual progression. Use multi-omics-integration for the detailed fusion strategy.

## Output

Return only valid JSON with the keys shown below. Do not invent evidence or report a planned study as completed; a suggested gate is a planning tool, not trial authorization or a regulatory determination.

```json
{
  "current_evidence": [
    {
      "claim": "...",
      "source": "...",
      "species_or_population": "...",
      "version_or_date": "...",
      "replication_status": "..."
    }
  ],
  "stage": "...",
  "next_decision": "...",
  "falsifiable_gate": {
    "claim": "...",
    "supporting_result": "...",
    "challenging_result": "..."
  },
  "proposed_study": {
    "design": "...",
    "comparator": "...",
    "endpoint": "..."
  },
  "major_confounders": ["..."],
  "missing_inputs": ["..."],
  "stop_or_reassess_criteria": ["..."],
  "limitations": ["..."],
  "review_required": ["clinical", "laboratory", "statistical", "ethics", "privacy", "regulatory"]
}
```

Do not include explanations, commentary, or text outside the JSON. Seek the listed reviews before resource commitment or human application.
