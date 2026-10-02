---
name: clinical-risk-prediction
description: Applies a supplied risk rubric to explicitly documented clinical information and explains the result cautiously. Use for assistive risk categorization, not independent triage or clinical decision-making.
---

# Clinical Risk Assessment

Use this skill only to summarize risk indicators or apply an explicitly supplied risk rubric. The result is not a diagnosis, a validated prediction, or a substitute for professional assessment.

## Use stated criteria and evidence

- Identify the requested outcome, permitted risk levels, and any supplied scoring criteria.
- If the rubric or required criteria are absent, do not invent thresholds; state that risk cannot be reliably classified from the provided information.
- Consider only relevant details explicitly documented, such as symptoms, duration, findings, history, and test results.
- Preserve uncertainty and distinguish missing information from explicitly normal findings.
- Do not infer a probability, prognosis, or deterioration from incomplete data.

## State a cautious result

- Assign `LOW`, `MODERATE`, or `HIGH` only when those labels are allowed and the stated evidence supports the classification under the supplied criteria.
- If the evidence is insufficient or conflicting, say that the level cannot be determined reliably.
- Briefly tie the rationale to documented risk factors; do not overstate confidence.
- Do not recommend treatment, tests, or disposition, and do not use the result to replace clinical triage.

## Output

Return only valid JSON with the top-level keys `risk_level`, `rationale`, `evidence`, and `missing_inputs`. Set `risk_level` to a supported allowed level such as `"LOW"`, `"MODERATE"`, or `"HIGH"`, or to `"UNABLE_TO_DETERMINE"` when the rubric is absent or the evidence is insufficient or conflicting. Ground `rationale` in the supplied information and criteria, list the documented risk factors relied on in `evidence`, and use empty arrays when nothing applies.

```json
{
  "risk_level": "...",
  "rationale": "...",
  "evidence": ["..."],
  "missing_inputs": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
