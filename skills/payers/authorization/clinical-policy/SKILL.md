---
name: pa-clinical-policy
description: Interprets applicable payer prior-authorization clinical criteria and prepares evidence for requests or appeals. Use for policy reasoning; use pa-decision-automation for intake and workflow implementation.
---

# Prior Authorization Clinical Policy

Organize evidence against the actual policy; do not make a coverage decision, prescribe treatment, or infer medical necessity from a generic checklist.

## Identify governing materials

Obtain the payer, plan and benefit, jurisdiction, member coverage, service/drug and codes, date of service, provider and site, authorization status, and request or denial. Identify the policy, formulary, contract or plan terms and effective versions. For Medicare, check applicable national and local coverage determinations, jurisdiction-specific MAC articles and plan rules, where relevant. Do not assume one document is the complete coverage rule or that prior authorization guarantees payment.

## Evaluate and prepare

1. Determine whether the particular service and benefit require authorization, whether an existing approval applies, and the requested quantity, duration and site-of-care conditions. If authority or eligibility is missing, mark the result unknown.
2. Build a criterion-by-criterion table with exact policy citation, dated supporting evidence, status **supported / not supported / missing or unclear**, and specific next information. Distinguish a missing document from a failed clinical criterion. Do not invent diagnoses, lab thresholds or a universal definition of medical necessity.
3. For step therapy, identify the exact required agents, sequence, trial duration and permitted exceptions under the applicable policy. Document medication, dates, dose, response, intolerance, contraindication and prior-plan history where available. Do not assume common treatment pathways or clinically assess an exception without the treating clinician.
4. Check formulary restrictions, quantity limits, site-of-care conditions and available exceptions under the actual plan. Escalate treatment setting and urgency to the clinician; avoid blanket recommendations that the lowest-cost setting is suitable.
5. For a denial, compare the written reason and cited criterion with source evidence; assemble a proposed appeal or peer-to-peer packet addressing each disputed point, documented history and relevant dated guidelines. Verify the applicable appeal route, notice, deadline and expedited criteria for the specific benefit and jurisdiction; do not use generic turnaround times.
6. Track authorization and appeal dates, evidence requests, approval scope and expiry if provided. For FHIR PAS implementation details, consult the specific implementation guide and trading-partner requirements; do not assume an API mandate or response workflow applies universally.

## Output and limits

Return the policy/version and evidence matrix, missing documents, candidate questions and next steps, citing supplied authoritative sources. Use minimum necessary information and secure handling. A qualified clinician and payer/appeals specialist must review clinical claims, exceptions, urgency and any submission; do not claim approval, denial or an appeal was filed.
