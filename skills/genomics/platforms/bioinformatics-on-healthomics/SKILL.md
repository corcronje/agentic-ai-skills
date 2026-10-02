---
name: bioinformatics-on-healthomics
description: Plans, packages, and troubleshoots bioinformatics workflows on AWS HealthOmics. Use for HealthOmics workflow execution and infrastructure; use domain-specific skills for choosing QC, variant-calling, or transcriptomic methods.
---

# Bioinformatics Workflows on AWS HealthOmics

Translate a defined scientific pipeline into a reproducible managed workflow. Do not claim a workflow was registered or run without observing its status.

## Define and prepare

- Establish assay, organism, samples and formats, intended outputs, reference assembly and annotations, analysis goals, compute and budget constraints, AWS account/region, and data sensitivity. Choose the appropriate analysis skill for the scientific method; validate the pipeline on representative test data before production.
- Select a supported workflow engine and version, such as WDL, Nextflow or CWL, based on the existing workflow and current HealthOmics documentation. Specify sample-level inputs, declared outputs, CPU, memory, storage, retries, and parameter schema. Lint with appropriate engine tools and check HealthOmics-specific syntax and output requirements.
- Record workflow revision, engine version, container image digests, tool versions, reference/index checksums, parameters and input object versions. Check assembly, contig names, indexes, read groups, and sample identities before submission.

## Plan infrastructure and execution

- Verify current regional availability, supported input and output locations, registry access and engine limitations in AWS documentation. Arrange authorized S3 locations, accessible container images and an appropriately scoped HealthOmics service role; use ECR or a supported registry mapping when required, not an assumed mandatory pull-through cache.
- Assess IAM, bucket and KMS policies, encryption, logs, retention and network configuration for every data path. If sensitive data are involved, verify applicable agreements and current service eligibility; minimize identifiers in logs. Obtain authorization before creating resources, transferring data or incurring charges.
- Package the entry point and imports, register the workflow, verify it is ready, then submit an explicit validated parameter set and output location. Cache only when approved and supported, with inputs, references and containers pinned; verify cache scope, permissions, retention and invalidation so stale or cross-project results are not reused.
- Monitor run status, engine and task logs, and outputs. On failure check missing objects, access permissions, registry/image access, parameter types, resource exhaustion and reference mismatch; fix the identified cause, version the change and rerun. Do not treat submission as success.

## Output and limits

Return only valid JSON with the top-level keys shown below. Validate any CLI/API syntax placed in `commands` against current documentation and available tools; no particular MCP server is assumed. Set `run_status` fields only from observed run state — never from submission alone — and use `execution_status` of `"planned"` unless registration or execution was actually observed.

```json
{
  "plan": {
    "scientific_pipeline": "...",
    "engine": "...",
    "engine_version": "..."
  },
  "input_manifest": [
    {
      "input": "...",
      "location": "...",
      "version_or_checksum": "..."
    }
  ],
  "provenance": {
    "workflow_revision": "...",
    "container_digests": ["..."],
    "tool_versions": ["..."],
    "reference_checksums": ["..."],
    "parameters": {}
  },
  "infrastructure": {
    "region": "...",
    "storage_locations": ["..."],
    "iam_and_kms_notes": "...",
    "registry_access": "..."
  },
  "cost_drivers": ["..."],
  "validation_checks": ["..."],
  "commands": ["..."],
  "run_status": {
    "observed": false,
    "status": "...",
    "output_locations": ["..."]
  },
  "execution_status": "planned",
  "missing_inputs": ["..."],
  "limitations": ["..."],
  "review_required": true
}
```

Research outputs require scientific review and are not clinical validation. Do not include explanations, commentary, or text outside the JSON.
