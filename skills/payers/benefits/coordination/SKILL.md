---
name: coordination-of-benefits
description: Organizes payer-order and secondary-payment questions for claims involving multiple coverage plans. Use for coordination-of-benefits review, not for automatic claim adjudication.
---

# Coordination of Benefits

Determine what information is needed to evaluate payer order and secondary payment. Coverage and payment rules vary by plan, jurisdiction, service date, and program; do not assume an order or amount when a governing rule is missing.

## Identify coverage and rules

- List each potentially applicable plan and confirm its coverage dates, enrollee relationship, service date, benefit type, and relevant plan provisions. Include accident, workers' compensation, or liability coverage when documented.
- When Medicare is involved, verify the applicable Medicare Secondary Payer situation and current CMS guidance, including the basis of entitlement and relevant employment or coverage facts. Do not assume Medicare is primary or secondary.
- For commercial coverage, check the applicable state rules and both plans' coordination provisions; dependent-child rules and court orders can affect the outcome. For Medicaid, verify applicable third-party-liability and state-program requirements, including exceptions.

## Evaluate and document

- Obtain the primary payer's remittance and the secondary plan's actual calculation method before estimating payment. Distinguish allowed amounts, prior payments, contractual adjustments, and member responsibility.
- If the plan method, payer order, coverage, or remittance is unavailable, state that the determination or calculation is pending. Do not substitute a generic payment formula.
- Verify whether crossover submission is automatic and whether conditional-payment recovery applies before recommending billing action.

## Output

Return only valid JSON with the structure below. State `payer_order` only when a governing rule supports it; otherwise set `determination_status` to `"pending"`. Set `payment_calculation` to `null` unless the plan method, remittance, and all inputs are known — never substitute a generic payment formula. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "determination_status": "...",
  "payer_order": [
    {
      "position": "...",
      "plan": "...",
      "basis": "..."
    }
  ],
  "governing_rule": {
    "citation": "...",
    "effective_date": "..."
  },
  "payment_calculation": {
    "method": "...",
    "allowed_amount": "...",
    "prior_payments": "...",
    "secondary_payment": "...",
    "member_responsibility": "..."
  },
  "missing_evidence": ["..."],
  "next_steps": ["..."],
  "review_required": true
}
```

Refer uncertain or consequential cases to the payer or qualified benefits staff.
