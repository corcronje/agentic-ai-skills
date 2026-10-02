---
name: edc-data-validation
description: Designs reproducible edit checks and review reports for clinical-trial EDC exports or SDTM datasets. Use for trial data cleaning and cross-form validation; use cdisc-compliance for general standards interpretation.
---

# EDC Data Validation

Design study-specific checks that identify records for data-management review, not diagnoses or automatic corrections.

## Establish the validation plan

- Obtain the protocol and amendments, data-management plan, export cut, schema, form and visit definitions, identifier keys, units, reference ranges, and approved edit-check specifications. For SDTM, obtain the applicable SDTM/implementation guide, controlled terminology release, submission requirements, and study metadata. Record versions and effective dates; do not assume a current standard applies to a historical study.
- Define check IDs, populations, prerequisites, severity, handling of missing or indeterminate values, and query routing with the study team. Apply least-privilege access and use pseudonymous IDs in reports; protect linkage files and avoid PHI in logs.

## Perform checks

1. Validate expected files, variables, types, key uniqueness and referential integrity; distinguish a missing dataset from a valid empty dataset. Keep original values and flag parsing or conversion failures.
2. Compare vital signs and labs with **study-approved** limits for test, unit, age and context. Normalize units only with documented conversions; check applicable lab-specific upper limits before a protocol-defined liver-safety screen. A flag is not a clinical finding. Do not invent pediatric multipliers or universal thresholds.
3. Where the protocol and data support it, compare consent, randomization, adverse event, disposition, visit, medication and exposure dates and statuses. Check record relationships and visit windows, allowing unscheduled events and legitimate exceptions. Flag missing evidence as unknown rather than asserting inconsistency.
4. Preserve partial dates and precision. Compare possible date intervals when possible; only derive imputed dates if an approved analysis plan specifies the algorithm and flags. Never overwrite source or assume SDTM requires imputation.
5. For SDTM, check domain metadata, required/expected/permissible variables and versioned terminology including extensible codelists against the study's rules. Build define.xml only from approved metadata with the specified schema/version; validate using a suitable authorized validator. A skeleton is not submission-ready.

## Output and limits

Test boundary dates, missing data, unit mismatch and empty results before reporting. Return only valid JSON with the top-level keys `check_catalog`, `findings`, `run_metadata`, `proposed_queries`, and `limitations`. Each `check_catalog` entry must contain string values for `check_id`, `description`, `population`, `severity`, and `logic` (reproducible code or pseudocode matched to the supplied schema). Each `findings` entry must contain string values for `record_key` (pseudonymous), `check_id`, `rule_version`, `observed_value`, `expected_condition`, `source`, `severity`, and `review_status`. Record the input cut, tool versions, counts, and skipped checks with reasons in `run_metadata`; set `run_metadata.executed` to `false` unless the checks actually ran, and never report a finding, execution, or submission readiness without actual evidence. Use `proposed_queries` for items needing authorized human review and empty arrays when nothing applies.

```json
{
  "check_catalog": [
    {
      "check_id": "...",
      "description": "...",
      "population": "...",
      "severity": "...",
      "logic": "..."
    }
  ],
  "findings": [
    {
      "record_key": "...",
      "check_id": "...",
      "rule_version": "...",
      "observed_value": "...",
      "expected_condition": "...",
      "source": "...",
      "severity": "...",
      "review_status": "..."
    }
  ],
  "run_metadata": {
    "executed": false,
    "input_cut": "...",
    "tool_versions": ["..."],
    "counts": {
      "records_checked": 0,
      "findings": 0
    },
    "skipped_checks": [
      {
        "check_id": "...",
        "reason": "..."
      }
    ]
  },
  "proposed_queries": ["..."],
  "limitations": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
