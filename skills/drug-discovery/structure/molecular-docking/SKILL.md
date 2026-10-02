---
name: molecular-docking
description: Prepares and validates receptor-ligand docking and virtual screening calculations. Use for docking execution and pose QC, not general structure analysis or campaign-level drug-design strategy.
---

# Molecular Docking

## Define inputs and preparation

Record target, structure accession or file and version, biological assembly, chain, bound ligand, pocket, ligand library and intended comparison. Inspect experimental quality, missing residues, alternate conformers, cofactors, metals and relevant water networks; predicted models need separate local-confidence assessment. Retain the original structure and document every change. Some metals, covalent ligands and unusual residues need specialized parameterization rather than automatic preparation.

Choose protonation and tautomer states for receptor and ligands in the relevant environment, considering uncertainty and potentially multiple states. Preserve ligand stereochemistry, salts, atom identity and mappings; enumerate ambiguous stereoisomers only under an explicit policy. Generate 3D conformers and use a preparation tool compatible with the selected docking engine, such as a version-matched Meeko/Vina workflow. Check charges, atom types, torsions, hydrogens, cofactors and PDBQT output visually and programmatically; no preparer guarantees correct chemistry.

## Configure and validate

1. Define the pocket from a co-crystal ligand or a justified site hypothesis. Record center and each box dimension in the receptor's coordinate frame. Make the box large enough for plausible poses without making the search needlessly broad; check boundaries visually. Retain or remove individual waters based on structural evidence and method support, not a blanket rule.
2. Record software and preparation versions, receptor and ligand hashes, scoring function, box, search effort, seed, CPU settings, output modes and failures. Test search effort and independent seeds for convergence on representative ligands instead of assuming a fixed exhaustiveness is sufficient.
3. If an experimental complex is available, remove its ligand, redock and compare symmetry-aware heavy-atom RMSD to the reference after appropriate receptor alignment. A roughly 2 Å threshold is a common pose-recovery benchmark, not proof of screening performance. Investigate failure before prospective screening; if no reference exists, state that pose recovery is untested.
4. When known actives and suitable property-matched decoys or inactives exist, benchmark enrichment and uncertainty using a held-out evaluation and prevent ligand or scaffold leakage. Redocking alone cannot establish enrichment. If validation data are unavailable, label the screen exploratory.
5. Inspect representative poses for clashes, plausible geometry, key contacts and state sensitivity; aggregate results at the original compound level without hiding failed states. Scores are approximate and setup-dependent, not measured affinities. Comparison across receptors, grids, scoring functions or chemotypes needs particular caution.

## Output and limits

Return only valid JSON with the keys shown below. Report only computed values, include failures and missing controls explicitly, and never invent results or equate docking scores with measured affinity or clinical efficacy.

```json
{
  "preparation_decisions": ["..."],
  "site": {
    "definition_basis": "...",
    "center": [0.0, 0.0, 0.0],
    "box_dimensions": [0.0, 0.0, 0.0]
  },
  "parameters": {
    "software_versions": {"...": "..."},
    "receptor_hash": "...",
    "ligand_library_hash": "...",
    "scoring_function": "...",
    "seed": 0,
    "search_effort": "..."
  },
  "validation": {
    "pose_recovery_rmsd": null,
    "enrichment": null,
    "missing_controls": ["..."]
  },
  "results": [
    {
      "compound_id": "...",
      "best_score": null,
      "pose_notes": "...",
      "flags": ["..."]
    }
  ],
  "failures": ["..."],
  "limitations": ["Scores are approximate, setup-dependent ranking signals, not measured affinities."],
  "review_required": ["structural chemist"],
  "next_steps": ["orthogonal binding and functional experiments"]
}
```

Do not include explanations, commentary, or text outside the JSON.
