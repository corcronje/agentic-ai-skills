---
name: claims-analytics
description: Designs reproducible claims-data parsing and analytical screening workflows, including duplicate detection and provider comparisons. Use for analytics, not for individual billing determinations or fraud findings.
---

# Claims Analytics

Design analyses of claims and remittances without treating statistical flags as proof of improper billing or fraud.

## Establish the data

- Identify the claim type and transaction format, service dates, payer, jurisdiction, available claim and line identifiers, adjustment history, and data dictionary. Restrict access to the minimum necessary information.
- For X12 837 or 835 data, use a parser that understands the applicable transaction implementation and interchange delimiters. Preserve claim, line, provider, subscriber, and adjustment context; validate totals and report malformed or unsupported records rather than silently defaulting values.
- Specify how replacements, reversals, adjustments, and resubmissions are reconciled. Keep original identifiers and retain an auditable link between source and derived records.

## Analyze and validate

- Define candidate duplicate keys and distinguish exact matches from near matches. Review service dates, units, modifiers, claim status, and corrections before treating a match as an error.
- Compare provider patterns with suitably defined peers, accounting for specialty, geography, population, payer mix, volume, and uncertainty. Small denominators and case mix can create misleading outliers.
- If screening for coding edits, use the relevant payer's versioned rules effective on the date of service, including applicable modifiers and units. A flagged pair is not an adjudication decision.
- Use digit-distribution or estimated-time tests only when their assumptions fit the data. Fee schedules, overlapping services, and incomplete records can invalidate simplistic interpretations.

## Output

Return only valid JSON with the structure below. Flagged records are reviewable candidates, not billing determinations or fraud findings. When code is requested, place it in `code` as a string appropriate to the supplied schema and installed tools, with explicit validation and no invented data; otherwise set it to `null`. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "input_coverage": {
    "records_received": "...",
    "records_parsed": "...",
    "malformed_or_unsupported": "..."
  },
  "reconciliation_rules": ["..."],
  "analysis_parameters": ["..."],
  "counts": {
    "candidates_flagged": "...",
    "exact_matches": "...",
    "near_matches": "..."
  },
  "candidate_records": [
    {
      "record_id": "...",
      "flag_type": "...",
      "rationale": "..."
    }
  ],
  "limitations": ["..."],
  "code": "...",
  "review_required": true
}
```

Statistical flags require qualified human review before any billing or compliance action.
