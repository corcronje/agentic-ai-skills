---
name: ehr-data-parsing
description: Parses HL7 v2 messages and FHIR resources into traceable structured extracts. Use for interoperability message and resource extraction, not free-text clinical summarization or clinical interpretation.
---

# EHR Data Parsing

Convert supplied HL7 v2 or FHIR data without losing source context or treating extracted values as clinical conclusions.

## Identify the interface

- Request message or FHIR release, profile and implementation guide, transport/framing, encoding, data dictionary, source and destination schema, and a de-identified sample. Determine intended records, date range and authorized access; exclude unnecessary identifiers and protect logs and exports.
- Select a parser that supports the stated release and profile. Verify installed library and API versions before offering executable code; do not assume a current FHIR library targets R4. Do not split messages on arbitrary newlines or assume default X12-style delimiters.

## Parse and preserve context

1. **HL7 v2:** Read MSH-defined separators, version, message type and control ID; respect segment framing, escape sequences, repeating fields and optional segments. Retain PID identifier authority, PV1 encounter, and OBR order context for each OBX. Use OBX-2 to interpret OBX-5, retaining code system, units, reference range, status and observation time. For ADT use PID/PV1; for orders use ORC/OBR; do not label every OBX as a lab.
2. **FHIR:** Validate the stated resource profile. Iterate all Bundle entries without overwriting resources of the same type; resolve references by full URL or identity with explicit handling of missing and external references. For Patient, Observation, Condition and MedicationRequest retain identifiers, code system/version, status, relevant references and all applicable choice types, components and time precision. Select coding by system, not array position.
3. If fetching paginated bundles is authorized, follow validated `next` links within the approved server and access scope; detect cycles and report incomplete pages. Otherwise report that only supplied pages were processed. Preserve preliminary, corrected and final statuses and apply any analysis filter explicitly rather than silently dropping records.
4. Represent missing, absent, malformed and unsupported values distinctly. Do not invent dates, diagnoses, unit conversions or equivalence between HL7 and FHIR fields. HL7-to-FHIR mapping requires a versioned implementation-specific mapping and review, not a segment-to-resource one-to-one assumption.

## Output and checks

Test repeats, escaped separators, missing segments, multiple resources, choice types, reference resolution and pagination before reporting results. Return only valid JSON with the top-level keys `status`, `parser`, `schema_mapping`, `records`, `lineage`, `counts`, `rejected_records`, `checks`, `missing_inputs`, and `limitations`. Set `status` to `"parsed"`, `"partial"`, or `"not_executed"`; never report `"parsed"` or a passing check unless parsing or validation actually ran. Use `records` for the structured extracts (objects whose fields follow the agreed destination schema, representing missing, malformed and unsupported values distinctly), `lineage` for source-to-output field tracing, `counts` for processed/rejected/incomplete totals, and `checks` for completeness and code-system results against user-supplied thresholds and value-set versions. Use empty arrays when nothing applies.

```json
{
  "status": "parsed",
  "parser": {
    "library": "...",
    "version": "...",
    "standard": "...",
    "profile": "..."
  },
  "schema_mapping": [
    {
      "source_field": "...",
      "output_field": "...",
      "rule": "..."
    }
  ],
  "records": [{}],
  "lineage": [
    {
      "output_field": "...",
      "source": "..."
    }
  ],
  "counts": {
    "processed": 0,
    "rejected": 0,
    "incomplete_pages": 0
  },
  "rejected_records": [
    {
      "source": "...",
      "reason": "..."
    }
  ],
  "checks": [
    {
      "check": "...",
      "result": "...",
      "threshold": "..."
    }
  ],
  "missing_inputs": ["..."],
  "limitations": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON.
