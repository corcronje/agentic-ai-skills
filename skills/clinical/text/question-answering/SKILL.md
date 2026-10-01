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
- If the text does not answer the question, respond: `Not available in the provided text.`
- If the text is ambiguous or conflicting, state that rather than resolving it by assumption.
- Do not add medical advice, recommendations, or external facts.

## Output

Use this format:

```text
Answer: [Answer or "Not available in the provided text."]
Evidence: [Brief supporting excerpt, or "No supporting evidence in the provided text."]
```

Keep the evidence brief and relevant. Do not include an unsupported answer.
