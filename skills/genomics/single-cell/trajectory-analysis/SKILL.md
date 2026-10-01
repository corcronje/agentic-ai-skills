---
name: trajectory-analysis
description: Plans single-cell state connectivity, pseudotime, RNA velocity, and fate-probability analyses. Use after single-cell preprocessing when investigating transitions; not for general preprocessing or assigning cell identities.
---

# Single-Cell Trajectory Analysis

Trajectory methods infer hypotheses from sampled states; arrows and pseudotime do not prove lineage, physical time or causal direction. Establish species, tissue, biological question, donor/time-point design, preprocessed expression, graph, annotations and relevant prior biology.

## Choose a method and check inputs

- Use PAGA for coarse connectivity between existing clusters on a documented neighbor graph; its plotting threshold changes displayed edges, not the underlying graph, and connectivity alone is not direction.
- For diffusion pseudotime, compute a diffusion representation and select a biologically justified root cell or population. Check disconnected components and test alternative plausible roots; direction and ordering depend on this choice.
- For RNA velocity, require aligned spliced and unspliced count layers, matching cells and genes, a compatible assay and adequate kinetic signal. Check barcode overlap and losses when merging. In scVelo, calculate appropriate moments; dynamical velocity requires fitted dynamics before velocity and latent time. Inspect gene-level fits and compare with known biology rather than relying on stream plots.
- For CellRank, select a kernel supported by the installed version and evidence: velocity from a credible velocity graph, pseudotime from a defensible root, real time from experimental time points, or a differentiation-potential proxy when justified. A proxy does not make direction certain. Build transition matrices, inspect macrostates before selecting terminal states and estimating fate probabilities; justify any kernel weights and sensitivity analysis.

## Validate and preserve provenance

- Check sample representation, batch effects, cell-quality and doublet artifacts, graph connectivity, root/terminal choices, and parameter sensitivity. If the neighbor graph changes, recompute dependent velocity graphs and transition models. Validate inferred transitions with independent time-course, lineage tracing or perturbation evidence where feasible.
- Record input matrix and annotation versions, graph construction, representations, tool/container versions, random seeds, roots, terminal states, model settings and excluded cells. Treat spliced/unspliced layers and donor metadata as sensitive.

## Output and limits

Return only valid JSON with the top-level keys shown below. Populate `inferred_results` only if trajectories, pseudotime or fate probabilities were actually computed; otherwise leave it empty and set `execution_status` accordingly. Do not present model-estimated fate probabilities as measured clinical outcomes.

```json
{
  "method_rationale": {
    "method": "...",
    "why_suitable": "..."
  },
  "prerequisites": ["..."],
  "assumptions": ["..."],
  "inferred_results": [
    {
      "type": "...",
      "description": "...",
      "root_or_terminal_states": ["..."],
      "uncertainty": "..."
    }
  ],
  "sensitivity_checks": ["..."],
  "validation_needs": ["..."],
  "provenance": {
    "input_versions": "...",
    "tool_versions": ["..."],
    "seeds": ["..."],
    "parameters": {}
  },
  "execution_status": "...",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Use version-specific documentation for code and request scientific review before drawing biological conclusions. Do not include explanations, commentary, or text outside the JSON.
