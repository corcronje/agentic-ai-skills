---
name: clinical-data-standards
description: Guides terminology selection, grouping, and mapping across MedDRA, ICD, SNOMED CT, and LOINC. Use for clinical terminology design and crosswalk review; use clinical-coding-icd for its documented-diagnosis JSON task.
---

# Clinical Data Terminology Standards

Choose terminology and mappings for the intended use without inventing codes or implying that different coding systems are interchangeable.

## Define the mapping

- Identify the source concept, intended use, jurisdiction, terminology edition and release, and required output granularity. Preserve source text and qualifiers; do not infer missing clinical specificity.
- For adverse events, distinguish the recorded MedDRA lowest-level term from its preferred term and reporting hierarchy. Document the version and primary or alternate system-organ-class grouping used; avoid double counting people with multiple events.
- For ICD, identify the national modification and release before assigning or grouping codes. Use code lists appropriate to the research question rather than assuming a broad category captures a specific outcome.
- For SNOMED CT, distinguish concepts, descriptions, and relationships. For LOINC, match the component, property, time, specimen or system, scale, and method where relevant; distinguish an order panel from its component results.

## Validate mappings

- Use authoritative, licensed or otherwise accessible terminology releases and applicable maps. Record map version, direction, rules, unmatched concepts, and information lost in translation.
- A mapping may be one-to-many or context-dependent; do not reverse a forward crosswalk or invent a target code. Flag ambiguous mappings for expert review.
- For patient-specific ICD extraction, follow `clinical-coding-icd` and its output contract instead of changing its scope.

## Output

Return only valid JSON with the top-level keys `terminology`, `mappings`, `unmapped_concepts`, `ambiguities`, `missing_inputs`, and `status`. Set `status` to `"verified"` or `"cannot_verify"`; use `"cannot_verify"` and list what is needed in `missing_inputs` when reference data or required context is missing. Each entry in `mappings` must contain string values for `source_concept`, `source_system`, `target_code`, `target_system`, `version`, `direction`, and `evidence`. Record concepts that could not be mapped in `unmapped_concepts` and context-dependent or one-to-many cases needing expert review in `ambiguities`; use empty arrays when nothing applies.

```json
{
  "terminology": {
    "system": "...",
    "version": "..."
  },
  "mappings": [
    {
      "source_concept": "...",
      "source_system": "...",
      "target_code": "...",
      "target_system": "...",
      "version": "...",
      "direction": "...",
      "evidence": "..."
    }
  ],
  "unmapped_concepts": ["..."],
  "ambiguities": ["..."],
  "missing_inputs": ["..."],
  "status": "verified"
}
```

Do not include explanations, commentary, or text outside the JSON.
