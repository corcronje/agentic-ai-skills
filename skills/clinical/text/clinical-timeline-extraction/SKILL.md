---
name: clinical-timeline-extraction
description: Extracts documented clinical events and their stated dates or relative order from notes and records. Use when reconstructing a patient's event sequence without inventing missing timing.
---

# Clinical Timeline Extraction

Build a timeline from events and time references explicitly present in the supplied text.

## Extract events and time references

Include relevant documented events such as symptom onset, visits, admissions, diagnoses, treatments, medication changes, and test results. Capture the time expression associated with each event, including dates, durations, relative expressions, and explicitly stated order.

- Keep each event concise and close to the source wording.
- Preserve time expressions as written; do not convert dates, calculate durations, or resolve ambiguous dates.
- Use `"unknown"` when an event has no stated time reference.
- Do not add events or assume that an event occurred merely because another event commonly precedes it.

## Order events

- Sort events chronologically when the source provides enough information to compare their timing.
- Use explicit relative order when exact dates are unavailable.
- If timing is ambiguous or events cannot be compared, preserve their source order rather than guessing.
- Do not infer temporal relationships from the order of sentences alone unless the text clearly indicates sequence.

## Output

Return only valid JSON with exactly one top-level key, `timeline`. Each entry must have string fields `time` and `event`. Use an empty array when no clinical events are stated.

```json
{
  "timeline": [
    {
      "time": "...",
      "event": "..."
    }
  ]
}
```

Do not include explanations, commentary, or text outside the JSON.
