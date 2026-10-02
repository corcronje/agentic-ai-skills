---
name: clinical-report-generation
description: Drafts a structured clinical report from information explicitly supplied by the user. Use to organize notes into a concise, readable report without inventing findings or plans.
---

# Clinical Report Generation

Organize the supplied clinical information into a clear report. This task formats documented information; it does not create a diagnosis or recommend care.

## Gather documented details

Use only information explicitly present in the source. Preserve relevant qualifiers, uncertainty, dates, units, and distinctions between patient-reported history and observed findings. Do not infer missing details or resolve contradictions.

## Organize the report

Use the following sections, including each even when the source contains no information for it:

- **Patient Summary** — relevant context stated in the source
- **Clinical Findings** — reported symptoms, observations, examination details, and test results
- **Assessment** — documented diagnoses or impressions only
- **Plan** — documented treatments, medications, procedures, follow-up, or next steps only

For an unsupported section, write `Not documented.` Do not create recommendations to fill an empty Plan section.

## Write and review

- Use concise, professional language without changing clinical meaning.
- Remove repetition while retaining important distinctions.
- Ensure names, dates, medications, findings, and plans remain internally consistent.
- Do not add external facts, new diagnoses, or advice.

## Output

Return only valid JSON with the top-level keys `patient_summary`, `clinical_findings`, `assessment`, and `plan`, each a string containing that section's documented content. Use the string `"Not documented."` for any unsupported section.

```json
{
  "patient_summary": "...",
  "clinical_findings": "...",
  "assessment": "...",
  "plan": "..."
}
```

Do not include explanations, commentary, or text outside the JSON.
