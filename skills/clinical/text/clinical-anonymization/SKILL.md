---
name: clinical-anonymization
description: Replaces direct and contextual identifiers in clinical text with consistent placeholders while retaining clinical meaning. Use when preparing supplied health text for privacy-conscious sharing.
---

# Clinical Text Anonymization

Replace identifying details in the supplied text with consistent placeholders. Do not claim that the result meets a legal or regulatory de-identification standard.

## Identify information that could identify someone

Look for direct and indirect identifiers, including patient, clinician, and relative names; exact dates; addresses and precise locations; facility or employer names; record and government identifiers; contact details; and distinctive combinations of personal details.

## Replace identifiers consistently

- Use clear, indexed placeholders, for example `[PATIENT_1]`, `[CLINICIAN_1]`, `[DATE_1]`, `[LOCATION_1]`, `[ORGANIZATION_1]`, `[ID_1]`, and `[CONTACT_1]`.
- Use the same placeholder for each repeated reference to the same entity, and a new index for a different entity of the same type.
- Replace an identifying date or location wherever it appears, including in headers and quoted text.
- Do not guess an identity or add details that are absent from the source.
- Do not replace clinical terms merely because they are specific; retain medically relevant content unless it identifies a person or location.
- Do not calculate shifted dates or derive ages, dates, or locations. Generalize only when requested and supported by the text.

## Review the result

Check for overlooked identifiers, inconsistent placeholders, and accidental changes to clinical facts. Be especially attentive to rare occupations, unique events, and combinations of details that could identify someone.

## Output

Return only valid JSON with the top-level keys `anonymized_text`, `placeholders_used`, and `residual_risk_notes`. Set `anonymized_text` to the full anonymized text. List each distinct placeholder in `placeholders_used` with string values for `placeholder` and `type`. Use `residual_risk_notes` for remaining re-identification concerns, such as rare occupations or unique event combinations; use empty arrays when nothing applies. Do not include original identifier values anywhere in the output, and do not include a claim that the text is fully anonymous.

```json
{
  "anonymized_text": "...",
  "placeholders_used": [
    {
      "placeholder": "[PATIENT_1]",
      "type": "PATIENT"
    }
  ],
  "residual_risk_notes": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
