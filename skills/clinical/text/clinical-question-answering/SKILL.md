---
name: clinical-question-answering
description: Answers questions using only evidence stated in supplied clinical text. Use to retrieve specific details from notes, records, or patient summaries without filling gaps.
---

# Clinical Question Answering

Answer the user's question using only the supplied clinical text. Do not use outside sources or make clinical inferences.

## Find supporting evidence

- Identify exactly what the question asks for and locate the relevant passage.
- Preserve qualifiers, negation, uncertainty, units, and time context that affect the answer.
- Distinguish a documented diagnosis from a possibility or a patient-reported concern.
- Do not treat information that is not mentioned as explicitly absent.

## Respond accurately

- Answer directly and concisely, using the source's wording when practical.
- Paraphrase only when needed and do not change the meaning.
- If the text does not answer the question, set `status` to `"not_available"` and `answer` to `null`.
- If the text is ambiguous or conflicting, set `status` to `"ambiguous"` and state the ambiguity rather than resolving it by assumption.
- Do not add medical advice, recommendations, or external facts.

## Output

Return only valid JSON with the top-level keys `answer`, `status`, and `evidence`. Set `status` to `"answered"`, `"not_available"`, or `"ambiguous"`. Set `answer` to the direct answer string, or to `null` when `status` is `"not_available"`. Keep `evidence` a brief, relevant supporting excerpt from the provided text; set it to `null` when there is no supporting evidence. Do not include an unsupported answer.

```json
{
  "answer": "...",
  "status": "answered",
  "evidence": "..."
}
```

Do not include explanations, commentary, or text outside the JSON.
