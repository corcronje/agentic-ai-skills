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

Provide a prioritized strategy, evidence and counterevidence, versioned structures and computational settings, validation design, expert review and explicit go/no-go uncertainties. If structures, controls or experimental data are missing, specify them instead of inventing outputs or promising potency, safety or clinical success. Biologics and targeted-degrader ternary design require specialized workflows outside this skill.
