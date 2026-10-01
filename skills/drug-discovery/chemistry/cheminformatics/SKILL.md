---
name: cheminformatics
description: Guides molecular structure validation, descriptor calculation, chemical filtering, and similarity analysis. Use for small-molecule cheminformatics; not for molecular docking or clinical interpretation.
---

# Cheminformatics

Use the supplied structures and study objective to design a reproducible small-molecule analysis. Chemical heuristics are screening aids, not proof of efficacy, safety, or suitability as a drug.

## Prepare structures

- Identify the input format, compound identifiers, assay context, tool version, and intended use. Validate each structure and report invalid records rather than silently dropping them.
- Agree on salt handling, charge, tautomer, stereochemistry, and duplicate policies before calculating properties. Preserve a mapping from each processed structure to its source.

## Choose the analysis

- For property-based triage, report the calculated descriptors and individual rule violations. Treat Lipinski or Veber rules as context-dependent heuristics, not universal pass/fail criteria.
- Use structural-alert catalogs to flag potential assay interference for review; a flag alone does not establish that a compound is unsuitable.
- For similarity, choose and document the fingerprint type, radius, bit length, and stereochemistry settings. Compare fingerprints generated with identical settings and validate any similarity cutoff against the intended chemical series.
- For matched molecular pairs, use comparable measurements and units, document standardization and transformation rules, and report supporting pair counts and variability. Association does not establish a causal property change.

## Output

Provide the workflow, versioned parameters, retained and rejected record counts, results linked to input identifiers, and limitations. If code is requested, check the installed library API and surface invalid molecules and processing errors explicitly.
