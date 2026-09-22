---
name: clinical-coding-icd
description: Maps explicitly documented diagnoses in clinical text to supported ICD codes. Use when extracting or assigning diagnosis codes from medical records, clinical notes, or patient summaries.
---

# Clinical ICD Coding

Map documented diagnoses to ICD codes using the steps below. Do not treat this skill as a substitute for review by a qualified coding professional when coding decisions have clinical, billing, or regulatory consequences.

## Identify codable diagnoses

- Include only diagnoses or conditions explicitly documented in the source.
- Do not infer a diagnosis from symptoms, test results, medications, procedures, or other indirect evidence.
- Include a condition only when it is a codable diagnostic concept in the applicable code set.

## Select the diagnostic concept

- Interpret the documented diagnosis without changing its meaning.
- Preserve stated specificity, such as type, site, laterality, acuity, or severity, when the applicable code set supports it.
- Do not add details that are absent from the source.

## Assign and verify codes

- Use the ICD code set, jurisdiction, and version specified by the source or task.
- Select the most specific code that is supported by both the documented diagnosis and a reliable reference for that code set.
- Use a less-specific code only when it is supported by the documentation and reference.
- Do not guess, fabricate, or present an unverified code as correct. If the code set is unclear or no code can be confidently supported, leave that diagnosis out rather than inventing a code.

## Handle multiple diagnoses

- Evaluate each documented diagnosis independently and keep each code clearly associated with its diagnosis.
- Avoid duplicate entries for the same diagnosis, but keep distinct diagnoses separate.

## Output

Return only valid JSON with exactly one top-level key, `codes`. Each entry must contain string values for `diagnosis`, `icd_code`, and `description`. Use an empty array when no diagnoses can be confidently coded.

```json
{
  "codes": [
    {
      "diagnosis": "...",
      "icd_code": "...",
      "description": "..."
    }
  ]
}
```

Do not include explanations, commentary, or text outside the JSON.
