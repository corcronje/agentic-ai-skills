---
name: protein-structure-analysis
description: Analyzes protein coordinates, structural alignment, geometry, contacts, and candidate pockets. Use for structural characterization, not docking execution or medicinal-chemistry strategy.
---

# Protein Structure Analysis

## Establish structural provenance

Identify structure accession and release or supplied file hash, experimental method or prediction, model number, biological assembly, chains, residue numbering, sequence and task. Record software versions and parameters. Check missing atoms and residues, insertion codes, alternate conformations, ligands, metals and occupancy; select and report a consistent model and conformer rather than silently discarding them. Preserve the source and parsing warnings. For predicted structures, interpret local confidence separately from experimental B-factors.

## Choose the analysis

- **Parsing and conversion:** PDB and mmCIF contain models, chains, residues and atoms; mmCIF can represent structures beyond PDB format limits. Use a parser suited to the input, such as Biopython, and check conversion for lost metadata, identifiers or precision. Never assume a format conversion prepares a receptor for docking.
- **Alignment and RMSD:** establish residue correspondence by sequence/structural alignment, including insertion codes and gaps, then pair identical atom names. Superpose a specified fitting set and calculate RMSD on the specified evaluation set; for example, fit conserved Cα atoms and evaluate a loop separately. Report matched and excluded atoms, model, chains, units and selection. Equal-length lists alone do not ensure correct correspondence.
- **Backbone and secondary structure:** compute phi/psi only where contiguous backbone atoms exist; termini and chain breaks may be undefined. For DSSP, verify executable and library compatibility, model and chain mapping. Report missing assignments and distinguish secondary structure from a Ramachandran quality assessment.
- **Contacts and pockets:** specify atom/residue selection, cutoff and whether hydrogens, waters or ligands are included; distinguish geometric proximity from an actual hydrogen bond, which also requires appropriate chemical geometry. Use pocket detectors as hypotheses; report their version and configuration, and inspect cavities alongside known ligands, cofactors and conserved residues. Avoid discarding all heteroatoms or waters without considering the question.
- **Disorder and motion:** compare occupancy and B-factors within the experimental context, remembering resolution, refinement and crystal packing; a B-factor is not a direct measurement of dynamics. For NMR or simulation ensembles, align corresponding structures and report ensemble coverage and variability.

## Output and limits

Return only valid JSON with the keys shown below. Report measured values and units only if actually calculated; record missing data instead of guessing.

```json
{
  "provenance": {
    "accession_or_file": "...",
    "release_or_hash": "...",
    "method": "...",
    "model_number": null,
    "assembly": "...",
    "chains": ["..."]
  },
  "selections_and_mappings": ["..."],
  "methods": {
    "software_versions": {"...": "..."},
    "parameters": {"...": "..."}
  },
  "measurements": [
    {
      "name": "...",
      "value": null,
      "units": "...",
      "selection": "...",
      "computed": false
    }
  ],
  "missing_data": ["..."],
  "visual_qc": ["..."],
  "caveats": ["Structural observations and predicted pockets are hypotheses, not proof of binding or druggability."],
  "review_required": true
}
```

Do not include explanations, commentary, or text outside the JSON. Request domain-expert review before consequential use.
