---
name: drug-repurposing
description: Evaluates existing or investigational drugs as research hypotheses for new indications. Use for target-, signature-, or evidence-based repurposing prioritization, not patient prescribing or docking execution.
---

# Drug Repurposing

## Choose the discovery path

Define disease subtype, population, outcome, drug and target identifiers, and the decision being supported. With a disease-linked target, find compounds with relevant target engagement; with a disease expression signature, compare against drug-perturbation signatures; with both, run complementary analyses and assess whether their underlying evidence is independent. If neither exists, identify the data needed rather than fabricate candidates.

## Build an evidence table

1. Record the version, retrieval date, identifiers, query and source record for resources used. Open Targets can inform target–disease evidence, DGIdb drug–gene links, ChEMBL assay activities, DrugBank drug metadata, and LINCS/CMap perturbation signatures; check actual resource availability, licensing and provenance. Multiple databases may repeat the same primary study and are not automatically independent corroboration.
2. For each drug–target claim, verify molecular identity, interaction direction, assay type, species, potency units, assay conditions and primary source. A binder is not necessarily an inhibitor or activator. Assess whether the direction matches the disease hypothesis and whether evidence concerns the relevant tissue and disease context.
3. For signature reversal, document case/control design, differential-expression method, cell type, compound dose, exposure duration, controls and versioned reference signatures. Negative connectivity or network proximity is a hypothesis, not proof of therapeutic effect. For network methods specify graph version, edges, disease module, background and null model; assess tissue relevance and sensitivity.
4. Appraise human trials, observational findings, genetics, disease-model experiments and computational predictions by study quality, relevance, direction and independence rather than a fixed hierarchy or arbitrary numerical score. For observational data consider confounding by indication, selection and immortal-time bias; consider a target-trial design. For genetic instruments assess strength, colocalization, pleiotropy, tissue and replication; lifelong genetic effects need not predict short-term drug effects.

## Assess feasibility and next evidence

Compare assay potency with relevant unbound exposure at the site of action, accounting for protein binding, active metabolites, time course, target engagement and assay limitations; total plasma Cmax versus IC50 alone cannot establish feasibility. Check tissue penetration, formulation, prior studies and failures, drug interactions and safety in the proposed population. Existing approval does not establish safety or effectiveness for a new indication, route or dose. Record unknowns rather than imposing universal potency, connectivity or association thresholds.

Rank candidates transparently by evidence strength, mechanistic direction, exposure feasibility, safety concerns and critical unknowns; show negative evidence and avoid converting missing data into a favorable score. Propose a next discriminating experiment: disease-relevant target engagement and functional assays for computational leads, replication and relevant models for preclinical evidence, or rigorously designed prospective studies when justified. Trial phase, legal pathway and IP require qualified clinical, regulatory and legal review.

## Output and limits

Return only valid JSON with the keys shown below. Distinguish observed results from plans, show negative evidence, and never convert missing data into a favorable score or fabricate sources.

```json
{
  "evidence_table": [
    {
      "drug": "...",
      "target_or_signature": "...",
      "claim": "...",
      "evidence_type": "...",
      "direction": "...",
      "source": "...",
      "source_version": "...",
      "retrieval_date": "...",
      "independence_notes": "...",
      "quality_concerns": ["..."]
    }
  ],
  "candidates": [
    {
      "drug": "...",
      "indication_hypothesis": "...",
      "rationale": "...",
      "exposure_feasibility": "...",
      "safety_concerns": ["..."],
      "critical_unknowns": ["..."],
      "negative_evidence": ["..."]
    }
  ],
  "proposed_validation": ["..."],
  "missing_inputs": ["..."],
  "limitations": ["Candidates are research hypotheses, not treatment, dosing, trial-advancement, or regulatory recommendations."],
  "review_required": ["clinical", "regulatory", "legal"]
}
```

Do not include explanations, commentary, or text outside the JSON. Protect patient-level data; qualified experts must review before any clinical, trial, or regulatory decision.
