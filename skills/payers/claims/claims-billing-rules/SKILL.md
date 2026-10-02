---
name: claims-billing-rules
description: Reviews professional or facility billing rules and potential claim-edit issues against specified payer guidance. Use for documented billing compliance questions, not for assigning diagnoses or determining fraud.
---

# Claims Billing Rules

Evaluate the documented billing question against the applicable payer rules, jurisdiction, setting, and date of service. A pattern or edit flag is not a finding of fraud; refer consequential questions to qualified billing and compliance specialists.

## Establish the governing rules

- Identify the payer, plan, claim type, date of service, place of service, procedure codes, modifiers, units, and supporting documentation. Request missing facts rather than assuming payment eligibility.
- Verify the applicable version of the payer's policy and any relevant CMS NCCI edits, global-surgery rules, and code definitions. Do not apply a current edit to an earlier service without confirming its effective dates.
- For a potential code-pair edit, check the exact pair, edit type, effective period, modifier indicator, and payer instructions. A permissible modifier is not automatically justified; documentation must support the distinct service.
- For global periods and same-day services, verify the procedure-specific period and whether the record supports a separately reportable service. Do not infer modifier eligibility from a code alone.

## Review the evidence

- Distinguish documentation gaps, possible coding errors, contractual disputes, and patterns requiring further investigation. Compare like providers and account for case mix, volume, corrections, and legitimate variation.
- Never infer intent or make a fraud determination from an outlier, missing document, or billing pattern. Escalate potential legal issues through the organization's established review process.

## Output

Return only valid JSON with the structure below. Set `assessment` to `"unknown"` and never state a claim is payable or denied when the applicable policy or documentation is unavailable. `governing_rule` must reflect the verified rule and its effective date for the date of service. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "issue_summary": "...",
  "supporting_facts": ["..."],
  "governing_rule": {
    "rule": "...",
    "citation": "...",
    "version": "...",
    "effective_date": "..."
  },
  "assessment": "...",
  "uncertainty": ["..."],
  "documents_needed": ["..."],
  "next_steps": ["..."],
  "review_required": true
}
```

No fraud or intent determination is made; refer consequential questions to qualified billing and compliance specialists.
