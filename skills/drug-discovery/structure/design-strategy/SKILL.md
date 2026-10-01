---
name: structure-based-drug-design
description: Guides research strategy for small-molecule design using target structures, docking, and follow-up experiments. Use for campaign-level decisions, not docking commands, protein characterization, or repurposing evidence review.
---

# Structure-Based Drug Design Strategy

## Frame the decision

Identify the target and biological rationale, desired modulation, chemical series, decision stage, available assays and structure provenance/version. Review pocket resolution or prediction confidence, ligands, conformational states, missing residues, metals, waters and known SAR. No structure or pocket score alone establishes that a site is druggable.

## Select a strategy

1. Assess site shape, polar and hydrophobic contacts, flexibility, accessibility and evidence of ligand binding alongside selectivity and assay feasibility. Call a site promising, uncertain or challenging with evidence and alternatives; avoid universal volume or depth cutoffs. Cryptic and allosteric pockets need independent evidence of accessibility and function.
2. Define the site from a bound ligand or integrate pocket detection with biological and mutagenesis evidence. Document coordinates, protonation, cofactors and uncertain waters. Choose rigid docking for an adequately represented conformation, flexible-side-chain methods for local changes, or an ensemble when multiple relevant structures exist. Covalent and metal-dependent interactions require suitable specialized methods and validation.
3. For virtual screening, set a tractable property and quality-filter policy, then benchmark docking or pharmacophore hypotheses against known actives and appropriate decoys, with separated validation data. Check pose recovery where a co-complex exists; a successful redock does not prove enrichment. Choose retention fractions and resource budgets from performance, not fixed percentages.
4. Review top poses for clashes, interaction geometry, ligand strain, chemistry, selectivity and consistency with SAR; preserve chemical diversity and uncertainty. Scores are context-dependent ranking signals, not measured affinity. A structural chemist should choose compounds for orthogonal biophysical and functional assays, including counterscreens and follow-up dose-response studies.
5. Consider fragment screening when sensitive detection and structural follow-up are available; high-throughput assays can be preferable when robust scalable assays and suitable libraries exist. A hybrid may combine both.
6. Use MD to explore conformational and water hypotheses with documented force field, solvent, seeds, replicates and convergence checks. A stable trajectory does not establish affinity. Consider relative free-energy methods for suitable congeneric series with credible binding modes, an appropriate perturbation network, uncertainty and experimental calibration; they are not automatically more accurate than docking. MM-GBSA is an approximate rescoring option, not independent validation.

## Output and limits

Return only valid JSON with the keys shown below. If structures, controls, or experimental data are missing, list them in `missing_inputs` instead of inventing outputs or promising potency, safety, or clinical success.

```json
{
  "recommended_strategy": [
    {
      "priority": 1,
      "action": "...",
      "method": "...",
      "rationale": "..."
    }
  ],
  "evidence": ["..."],
  "counterevidence": ["..."],
  "inputs": {
    "structures": [
      {
        "accession_or_file": "...",
        "version": "..."
      }
    ],
    "computational_settings": {"...": "..."}
  },
  "validation_design": "...",
  "go_no_go_uncertainties": ["..."],
  "missing_inputs": ["..."],
  "assumptions": ["..."],
  "limitations": ["Scores and poses are hypotheses; biologics and targeted-degrader ternary design require specialized workflows outside this skill."],
  "review_required": ["structural chemist", "assay specialist"]
}
```

Do not include explanations, commentary, or text outside the JSON.
