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

When using SOAP, return these sections:

```text
Subjective:
...

Objective:
...

Assessment:
...

Plan:
...
```

Keep the summary concise and do not add commentary outside the requested format.
