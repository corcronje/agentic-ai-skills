---
name: pa-decision-automation
description: Designs auditable prior-authorization intake, rule evaluation and decision-support pipelines for X12 278 or FHIR PAS. Use for workflow engineering and analysis; use pa-clinical-policy for interpreting payer criteria.
---

# Prior Authorization Decision Automation

Build decision support around versioned policies and human review; historical decisions or model scores are not clinical evidence or a basis for autonomous denial.

## Specify inputs and safeguards

Identify payer, benefit, jurisdiction, request and service date, transaction direction, source schema and policy effective dates. Obtain the applicable X12 implementation guide and trading-partner companion guide or FHIR release, Da Vinci PAS profile/version and endpoint contract. Define authorized users, minimum necessary data, retention, access controls and an immutable audit trail. Use synthetic or de-identified examples.

## Design the pipeline

1. **Intake:** Use a version-aware X12 parser respecting ISA-defined delimiters, loops, hierarchical relationships, qualifiers and transaction boundaries; do not treat 278 as a flat set of segments. For PAS preserve all Bundle entries and resolve Claim, patient, provider, service lines and supporting information by reference, not resource type alone. Retain source identifiers and distinguish request from response. Validate profiles and reject or quarantine malformed and unsupported records.
2. **Evidence:** Derive features only from data available at the decision time with source/date, code system and version, units and missingness. Link lab results to the relevant test and policy window; distinguish evidence of treatment, failure, intolerance and contraindication. Missing claims or a missing lab is unknown, not proof of failure; medication counts and diagnosis-code length do not establish clinical criteria.
3. **Rules:** Bind each criterion to the correct payer, benefit, service, date and policy version. Evaluate as supported, not supported or unknown; preserve evidence and exception paths. Unknown, contradictory or out-of-scope cases route for information or qualified review. Emit proposed outcomes and criterion-level reasons; actual decision authority, notices and deadlines follow organizational policy and law. Fail closed to review if policy/configuration is absent.
4. **Evaluation:** Test transaction framing, multiple lines/resources, references, missing policy, date boundaries, exceptions, unknown values and idempotent resubmissions. Reconcile parsed counts and decision traces with source records and a reviewed reference set. Version code, policy, terminology, datasets and run settings.
5. **Optional analytics:** For denial patterns distinguish denominator, pending cases, overturned decisions, service mix and time period; suppress small cells. If modeling, define an appropriate task and temporal/patient-separated evaluation; prevent future-data leakage and evaluate calibration, errors and subgroup impact. Historical denials can encode bias; SHAP explains a model contribution, not a valid policy or clinical reason. Do not automate adverse determinations based on model output.

## Output and limits

Return only valid JSON with the structure below. Describe only what was actually designed or executed; `executed` must state what truly ran, and `rule_trace` entries evaluate each criterion as `"supported"`, `"not supported"`, or `"unknown"`. Never fabricate decisions, claim regulatory compliance, or place patient data in the output. Do not include explanations, commentary, or text outside the JSON.

```json
{
  "architecture": "...",
  "inputs": [
    {
      "source": "...",
      "format": "...",
      "version": "..."
    }
  ],
  "mappings": ["..."],
  "rule_trace": [
    {
      "criterion": "...",
      "policy_version": "...",
      "status": "...",
      "evidence": "..."
    }
  ],
  "test_plan": ["..."],
  "failure_paths": ["..."],
  "executed": "...",
  "outstanding_reviews": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Adverse determinations are never automated; unknown or out-of-scope cases route to qualified human review.
