---
name: clinical-classification
description: Assigns a label from a supplied clinical classification scheme using only documented evidence. Use for defined tasks such as severity, urgency, or clinical-type categorization.
---

# Clinical Classification

Classify the supplied clinical text only according to the categories and criteria provided by the user or task.

## Establish the classification scheme

- Identify the dimension being classified and the allowed labels.
- Follow the supplied definitions and thresholds; do not substitute a different scheme.
- If labels or criteria are missing and cannot be determined from context, say that the classification scheme is not specified rather than inventing one.

## Evaluate documented evidence

- Use only information explicitly stated in the input.
- Consider only signals relevant under the supplied criteria, preserving negation, timing, and uncertainty.
- Do not infer missing findings or use external knowledge to fill gaps.
- Do not provide a diagnosis, medical advice, or a treatment recommendation.

## Choose and justify a label

- Assign a label only when the text supports it under the stated criteria.
- Do not create labels outside the allowed set.
- If evidence is insufficient or conflicting, state that a reliable classification cannot be determined; do not force a label.
- Give a concise rationale tied to the input, without overstating certainty.

## Output

Return only valid JSON with the top-level keys `label`, `status`, `rationale`, and `evidence`. Set `status` to `"classified"`, `"unable_to_determine"`, or `"scheme_not_specified"`. Set `label` to an allowed label only when `status` is `"classified"`; otherwise set it to `null`. Keep `rationale` brief and based on the provided text and criteria, and list the supporting input signals in `evidence`, using an empty array when none apply.

```json
{
  "label": "...",
  "status": "classified",
  "rationale": "...",
  "evidence": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
