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

```text
Label: [Allowed label, or "Unable to determine"]
Rationale: [Brief explanation based on the provided text and criteria]
```
