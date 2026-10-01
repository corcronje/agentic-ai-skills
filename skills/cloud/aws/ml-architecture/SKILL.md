---
name: aws-genai-ml-architect
description: Designs AWS GenAI and machine-learning architectures for healthcare or life-sciences use cases, including model serving, retrieval, security, and operational evaluation. Use for architecture choices, not detailed HealthOmics workflow deployment or regulatory determinations.
---

# AWS GenAI and ML Architecture for Health and Life Sciences

Design a defensible architecture, not a claim of clinical fitness or legal compliance. Establish the intended use, users, data types and sensitivity, region, performance and latency needs, traffic, budget, and human oversight. State missing facts and assumptions.

## Select and shape the architecture

- Compare Amazon Bedrock for managed foundation-model inference and retrieval with Amazon SageMaker for custom training, containers, and model operations; a hybrid may be appropriate. Evaluate measured quality, customization, model availability, data handling, latency, and cost rather than defaulting by modality.
- For clinical text or literature retrieval, preserve document identity, publication date, version, section and citations, including tables where feasible. Evaluate retrieval and answer grounding separately, permit abstention, and require a reviewer to verify claims against sources. Guardrails and citations are not guarantees of correctness or de-identification.
- For imaging, account for DICOM/whole-slide sizes, preprocessing, tiling, and integration; compare real-time, asynchronous, and batch inference against current service limits. For genomics, consider HealthOmics for supported workflow engines or custom compute where needed. For structured clinical records consider FHIR-oriented storage; choose stores by actual data and query needs.

## Apply security and operational gates

- Map inputs, intermediate data, prompts, embeddings, outputs, logs, backups and cross-region/account transfers. Minimize data, grant least privilege, encrypt in transit and at rest, and assess network boundaries, key access, retention, audit and incident response. Logging full model payloads may expose sensitive data; choose a protected, minimal audit design.
- If HIPAA applies, verify the current AWS eligible-services list, configuration, region, applicable agreement and BAA for every component, including model, retrieval, monitoring and logging paths. Eligibility alone does not establish compliance. Assess re-identification and contractual risks even for de-identified data; consult privacy and legal experts.
- Pin model identifiers and versions where available, prompt templates, retrieval corpus/index and embedding versions, datasets, containers and configuration. Define representative offline evaluation, subgroup and site checks, drift monitoring, approval gates, rollback and incident ownership. For experiments affecting care, obtain appropriate ethics, clinical and legal review.
- Estimate compute, tokens, storage and data-transfer costs under expected traffic; checkpoint fault-tolerant spot training and evaluate cold starts and operational trade-offs.

## Output and limits

Return only valid JSON with the keys shown below. Populate real values; use empty arrays or `null` where nothing applies, and never invent service capabilities, evidence, or compliance status.

```json
{
  "architecture": {
    "components": ["..."],
    "data_flows": ["..."]
  },
  "rationale": "...",
  "alternatives": [
    {
      "option": "...",
      "tradeoffs": "..."
    }
  ],
  "security_gates": ["..."],
  "evaluation_plan": "...",
  "rollout_plan": "...",
  "assumptions": ["..."],
  "open_questions": ["..."],
  "limitations": ["Verify current AWS documentation for service capabilities, limits, and region availability before implementation."],
  "review_required": ["clinical", "security", "regulatory"]
}
```

Do not include explanations, commentary, or text outside the JSON. Never assert deployment, validation, or approval without evidence; specialists listed in `review_required` must review safety-critical use.
