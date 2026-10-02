---
name: clinical-summarization
description: Produces a concise, source-grounded clinical summary, including in SOAP format when requested. Use to condense clinical notes or histories while retaining important facts and uncertainty.
---

# Clinical Summarization

Summarize only the information present in the supplied clinical text. Prefer the requested format; if none is specified, use SOAP.

## Select and organize key information

- Retain relevant patient-reported symptoms and history, observed findings, documented assessments, and stated plans.
- Include important test results, medications, procedures, dates, units, and follow-up details when present.
- Keep patient-reported information distinct from observations and documented diagnoses.
- Do not convert a possible diagnosis into a confirmed one or treat an unmentioned detail as negative.

## Preserve meaning while condensing

- Remove repetition, not clinically meaningful details.
- Preserve negation, chronology, uncertainty, and qualifiers.
- Do not add interpretations, diagnoses, or recommendations.
- If the source is unclear or contradictory, retain that uncertainty instead of resolving it.
- Use `Not documented.` for empty sections.

## Output

Return only valid JSON with the top-level keys `format` and `sections`. Set `format` to the requested format name, or `"SOAP"` when none is specified. Each entry in `sections` must contain string values for `heading` and `content`; for SOAP, use the headings `Subjective`, `Objective`, `Assessment`, and `Plan` in that order. Use the string `"Not documented."` as the `content` of an empty section.

```json
{
  "format": "SOAP",
  "sections": [
    {
      "heading": "Subjective",
      "content": "..."
    },
    {
      "heading": "Objective",
      "content": "..."
    },
    {
      "heading": "Assessment",
      "content": "..."
    },
    {
      "heading": "Plan",
      "content": "..."
    }
  ]
}
```

Keep the summary concise. Do not include explanations, commentary, or text outside the JSON.
