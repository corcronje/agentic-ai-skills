---
name: clinical-data-structuring
description: Extracts explicitly stated clinical information from unstructured text and returns it as structured JSON. Use when converting clinical notes or narratives into machine-readable data.
---

# Clinical Data Structuring

Convert the supplied clinical text into the JSON structure below. Extract only information explicitly stated in the source; do not add conclusions or fill in missing details.

## What to extract

Organize relevant information into these categories:

- `symptoms`: symptoms, complaints, and signs
- `diagnoses`: diagnoses and other named conditions
- `medications`: medication names and any stated dosage or instructions
- `procedures`: procedures, treatments, and interventions
- `lab_results`: laboratory tests and their reported results
- `timeline`: events with associated dates, times, durations, or sequence information

Include details such as units, qualifiers, and temporal context when they appear in the source. Keep separate entries when they refer to distinct events or have meaningfully different context.

## Preserve source wording

- Keep extracted values in the original language and wording; do not translate, normalize, or silently correct them.
- Do not infer a diagnosis, relationship, date, dosage, unit, or other detail that is not explicitly stated.
- Do not resolve ambiguity using assumptions. Include only the stated information.
- Avoid duplicate entries, but do not merge mentions that differ in context or describe distinct events.

## Represent time

For each timeline event, use the stated time or date when available. If no time information is stated for an event, set its `time` value to `"unknown"`. Do not calculate or infer dates or durations.

## Output

Return only valid JSON with exactly these top-level keys. Use strings for entries in the first five categories and objects with `time` and `event` string fields for `timeline`. Use an empty array for any category with no explicitly stated information.

```json
{
  "symptoms": [],
  "diagnoses": [],
  "medications": [],
  "procedures": [],
  "lab_results": [],
  "timeline": [
    {
      "time": "...",
      "event": "..."
    }
  ]
}
```

Do not include explanations, commentary, or text outside the JSON.
