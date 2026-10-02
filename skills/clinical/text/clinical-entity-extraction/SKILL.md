---
name: clinical-entity-extraction
description: Extracts explicitly stated clinical entity spans and labels them by type. Use to turn clinical notes or narratives into a compact, structured list of conditions, symptoms, medications, procedures, and laboratory results.
---

# Clinical Entity Extraction

Extract clinical entities that appear explicitly in the supplied text. Do not infer, normalize, translate, or supplement them.

## Entity types

Use only these exact type labels:

- `DISEASE`
- `SYMPTOM`
- `MEDICATION`
- `PROCEDURE`
- `LAB_RESULT`

If an item does not clearly fit one of these types, omit it.

## Preserve context and wording

- Copy each entity span as it appears, preserving casing and wording.
- Retain stated dose, strength, units, and result within the span when they are part of the mention.
- Preserve clinically important qualifiers such as negation, uncertainty, and historical context where needed to avoid changing meaning. For example, retain that a symptom is denied rather than extracting it as present.
- Do not merge distinct mentions with different context. Avoid redundant duplicates when repeated mentions refer to the same entity in the same context.
- Do not infer a result, diagnosis, medication, or procedure from surrounding information.

## Output

Return only valid JSON with exactly one top-level key, `entities`. Each array item must have string fields `text` and `type`. Use an empty array when no supported entities are present.

```json
{
  "entities": [
    {
      "text": "...",
      "type": "SYMPTOM"
    }
  ]
}
```

Do not include explanations, commentary, or text outside the JSON.
