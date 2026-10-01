---
name: diagnostic-support
description: Organizes explicitly provided clinical information into cautious, evidence-linked diagnostic possibilities. Use to support clinical reasoning, not replace it, when reviewing notes or patient summaries.
---

# Diagnostic Support

Use the supplied clinical information to outline possible diagnostic explanations. This is decision support, not a diagnosis. Do not recommend tests, treatment, or a course of action.

## Review the available evidence

- Extract only documented symptoms, signs, history, examination findings, and test results relevant to the question.
- Preserve important qualifiers, timing, and uncertainty.
- Distinguish patient-reported information from observed findings when the source makes that distinction.
- Do not fill gaps or treat an unmentioned finding as absent.

## Offer possible explanations

- Suggest only possibilities that are reasonably supported by the provided evidence and relevant clinical knowledge.
- Do not infer a diagnosis from a single symptom when the evidence is insufficient.
- Include more than one possibility when appropriate; do not force a differential when none can be supported.
- Avoid unsupported claims about prevalence, likelihood, or severity.

## Explain and qualify

- Give a brief rationale for each possibility, tied to specific information in the input.
- Rank possibilities only when the evidence supports a meaningful order; otherwise present them without a ranking.
- Use cautious language such as "possible" or "may be consistent with." State important uncertainty and missing information.
- Never present a possibility as confirmed unless it is explicitly documented as a diagnosis in the source.

## Output

Return only valid JSON with the top-level keys `possible_diagnoses`, `status`, and `missing_information`. Each entry in `possible_diagnoses` must contain string values for `possibility`, `rationale`, and `uncertainty`, and an `evidence` array of strings quoting or closely paraphrasing the supporting input. Order entries only when the evidence supports a meaningful ranking. Set `status` to `"possibilities_identified"` or `"no_supported_possibility"`, and use an empty array for `possible_diagnoses` when no possibility is adequately supported.

```json
{
  "possible_diagnoses": [
    {
      "possibility": "...",
      "rationale": "...",
      "evidence": ["..."],
      "uncertainty": "..."
    }
  ],
  "status": "possibilities_identified",
  "missing_information": ["..."]
}
```

Do not include treatment recommendations, invented information, or any text outside the JSON.
