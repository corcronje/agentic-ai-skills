---
name: cdisc-compliance
description: Reviews clinical study data standards and submission metadata against a specified CDISC implementation and jurisdiction. Use for SDTM, ADaM, controlled terminology, and define.xml review; not for general EHR coding.
---

# CDISC Compliance Review

Assess study data and metadata against the applicable, identified standards. This review supports, but does not replace, sponsor standards and regulatory expertise.

## Establish the requirements

- Identify the study, submission jurisdiction, relevant dates, applicable SDTM and ADaM implementation guides, controlled terminology, and agency-specific requirements. Verify requirements against current authoritative sources rather than assuming a universal version.
- Obtain the mapping specifications, dataset metadata, define.xml, validation output, and reviewer documentation relevant to the question. Clearly distinguish supplied evidence from missing artifacts.

## Review traceability and consistency

- Check domain and variable mappings against the applicable implementation guide and documented study context. Distinguish source data, standardized data, and analysis derivations.
- Check subject identifiers, record keys, dates and units, controlled terminology, and dataset relationships. Preserve partial dates; do not silently impute them.
- Review analysis derivations and flags against the analysis plan, including how records trace to their sources. Check that define.xml describes datasets, variables, origins, codelists, and methods at the necessary level of detail.
- Investigate each validation finding in context. Record the applicable rule and version, affected records, impact, resolution or documented justification; do not assume every tool finding has the same regulatory consequence.

## Output

Return only valid JSON with the top-level keys `status`, `findings`, `open_questions`, `escalations`, and `missing_inputs`. Set `status` to `"reviewed"` or `"cannot_determine"`; use `"cannot_determine"` and list the absent artifacts in `missing_inputs` when compliance cannot be determined from the materials supplied. Each entry in `findings` must contain string values for `finding`, `standard`, `version`, `evidence`, `impact`, and `resolution_status`. Use `escalations` for ambiguous mappings and regulatory decisions that must go to the responsible specialists, and empty arrays when nothing applies.

```json
{
  "status": "reviewed",
  "findings": [
    {
      "finding": "...",
      "standard": "...",
      "version": "...",
      "evidence": "...",
      "impact": "...",
      "resolution_status": "..."
    }
  ],
  "open_questions": ["..."],
  "escalations": ["..."],
  "missing_inputs": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
