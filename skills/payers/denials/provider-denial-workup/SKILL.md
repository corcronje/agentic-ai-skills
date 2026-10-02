---
name: provider-denial-workup
description: Reviews payer claim denials and prepares evidence-based appeal drafts for provider review. Use for denial workup and remittance analysis, not for making coverage or fraud determinations.
---

# Provider Denial Workup

Assess a denial using the payer's stated reason, the claim record, and the applicable plan rules. Do not submit a claim or appeal without authorized human review.

## Identify the issue

- Collect the denial and service dates, payer and plan, claim identifier, service details, remittance adjustment and remark codes, and the payer's stated rationale. Minimize patient identifiers in the response.
- Verify code descriptions against the relevant current code set and read the complete remittance and denial notice; a code alone may not identify the full reason.
- Obtain the relevant policy, contract, authorization, claim submission history, and supporting record. Check the actual appeal deadline and procedure for this payer and notice; do not assume a generic time limit.

## Decide what is supported

- Separate a correctable submission or documentation problem from a disputed policy application, a potential benefit exclusion, and an unresolved clinical question.
- Match each denial reason to specific evidence and the applicable version of the policy. State missing information and weaknesses; do not invent facts, citations, likelihood of success, or clinical justification.
- Escalate medical-necessity, legal, or regulatory questions to the appropriate reviewer. Where payer order is the issue, use `coordination-of-benefits` for that separate determination.

## Output

Return only valid JSON with the structure below. Set `deadline_if_verified` to the confirmed appeal deadline for this payer and notice, or `"unknown"` — never a generic time limit. When an appeal draft is requested, put the full letter text in `appeal_letter_draft`, addressing each denial reason with referenced evidence and placeholders for unknown details; otherwise set it to `null`. The draft is for review, not submission. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "denial_reasons": [
    {
      "reason": "...",
      "codes": ["..."],
      "assessment": "...",
      "evidence": "..."
    }
  ],
  "governing_policy": {
    "citation": "...",
    "version": "..."
  },
  "deadline_if_verified": "...",
  "missing_evidence": ["..."],
  "review_checklist": ["..."],
  "appeal_letter_draft": "...",
  "limitations": ["..."],
  "review_required": true
}
```

No coverage or fraud determination is made; authorized human review is required before any claim or appeal submission.
