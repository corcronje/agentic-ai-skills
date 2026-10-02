# agentic-ai-skills

A collection of reusable healthcare and life-sciences skills for clinical data, research, and operational workflows.

Each skill lives at `skills/<domain>/<task>/<skill-name>/SKILL.md` and returns structured JSON.

## Skills

### Clinical

| Skill | Description |
| --- | --- |
| [Clinical ICD Coding](skills/clinical/coding/clinical-coding-icd/SKILL.md) | Maps explicitly documented diagnoses to supported ICD codes. |
| [EHR Data Parsing](skills/clinical/data/ehr-data-parsing/SKILL.md) | Extracts structured data from HL7 and FHIR sources. |
| [Clinical Data Standards](skills/clinical/data/clinical-data-standards/SKILL.md) | Guides clinical terminology selection, grouping, and mapping. |
| [Diagnostic Support](skills/clinical/decision/diagnostic-support/SKILL.md) | Presents cautious, evidence-linked diagnostic possibilities. |
| [Clinical Risk Prediction](skills/clinical/decision/clinical-risk-prediction/SKILL.md) | Applies a supplied risk rubric cautiously to documented information. |
| [Clinical Anonymization](skills/clinical/text/clinical-anonymization/SKILL.md) | Replaces identifying details with consistent placeholders while retaining clinical meaning. |
| [Clinical Classification](skills/clinical/text/clinical-classification/SKILL.md) | Applies a supplied classification scheme using documented evidence. |
| [Clinical Entity Extraction](skills/clinical/text/clinical-entity-extraction/SKILL.md) | Extracts documented clinical entities and labels them by type. |
| [Clinical Question Answering](skills/clinical/text/clinical-question-answering/SKILL.md) | Answers questions using evidence from supplied clinical text. |
| [Clinical Report Generation](skills/clinical/text/clinical-report-generation/SKILL.md) | Organizes documented information into a concise clinical report. |
| [Clinical Data Structuring](skills/clinical/text/clinical-data-structuring/SKILL.md) | Extracts clinical information into structured JSON. |
| [Clinical Summarization](skills/clinical/text/clinical-summarization/SKILL.md) | Condenses clinical text while retaining important facts and uncertainty. |
| [Clinical Timeline Extraction](skills/clinical/text/clinical-timeline-extraction/SKILL.md) | Organizes documented clinical events by stated date or relative order. |

### Clinical Trials

| Skill | Description |
| --- | --- |
| [CDISC Compliance](skills/trials/data/cdisc-compliance/SKILL.md) | Reviews clinical study data standards and submission metadata. |
| [EDC Data Validation](skills/trials/data/edc-data-validation/SKILL.md) | Designs study-specific clinical-trial data checks. |

### Genomics

| Skill | Description |
| --- | --- |
| [Bioinformatics on HealthOmics](skills/genomics/platforms/bioinformatics-on-healthomics/SKILL.md) | Plans and monitors reproducible managed bioinformatics workflows. |
| [NGS Quality Control](skills/genomics/sequencing/ngs-quality-control/SKILL.md) | Reviews sequencing reads, alignments, and coverage quality. |
| [Variant Calling](skills/genomics/sequencing/variant-calling/SKILL.md) | Plans reproducible germline and somatic short-variant calling. |
| [Cell Type Annotation](skills/genomics/single-cell/cell-type-annotation/SKILL.md) | Assigns and reviews single-cell identities using reference and marker evidence. |
| [Single-Cell RNA-seq Pipeline](skills/genomics/single-cell/scrna-seq-pipeline/SKILL.md) | Plans single-cell preprocessing, integration, and clustering. |
| [Trajectory Analysis](skills/genomics/single-cell/trajectory-analysis/SKILL.md) | Plans single-cell trajectory, velocity, and fate analyses. |
| [RNA-seq Analysis](skills/genomics/transcriptomics/rna-seq-analysis/SKILL.md) | Plans bulk expression quantification and differential analysis. |
| [Genomic Variant Interpretation](skills/genomics/variants/genomic-variant-interpretation/SKILL.md) | Reviews versioned evidence for genomic variant significance. |

### Multi-omics & Proteomics

| Skill | Description |
| --- | --- |
| [Multi-omics Pipeline](skills/omics/integration/multi-omics-pipeline/SKILL.md) | Implements reproducible multi-omics preparation and analysis. |
| [Multi-omics Integration](skills/omics/integration/multi-omics-integration/SKILL.md) | Selects and evaluates strategies for combining omics data. |
| [Quantitative Proteomics](skills/omics/proteomics/quantitative-proteomics/SKILL.md) | Plans proteomic experiments and differential-abundance analysis. |

### Medical Imaging

| Skill | Description |
| --- | --- |
| [DICOM Processing](skills/imaging/dicom/dicom-processing/SKILL.md) | Guides imaging de-identification, conversion, and release quality checks. |
| [Digital Pathology](skills/imaging/pathology/digital-pathology/SKILL.md) | Plans whole-slide image processing and research analysis. |
| [Radiology Preprocessing](skills/imaging/radiology/radiology-preprocessing/SKILL.md) | Plans modality-specific volume preprocessing and quality checks. |
| [Imaging Study Design](skills/imaging/research/imaging-study-design/SKILL.md) | Plans imaging studies, measurement choices, and validation. |

### Drug Discovery

| Skill | Description |
| --- | --- |
| [Cheminformatics](skills/drug-discovery/chemistry/cheminformatics/SKILL.md) | Guides molecular structure processing, property filtering, and similarity analysis. |
| [Drug Repurposing](skills/drug-discovery/repurposing/drug-repurposing/SKILL.md) | Evaluates evidence for potential new research indications. |
| [Structure-Based Drug Design](skills/drug-discovery/structure/structure-based-drug-design/SKILL.md) | Guides structure-based discovery strategy and validation. |
| [Molecular Docking](skills/drug-discovery/structure/molecular-docking/SKILL.md) | Plans and validates receptor-ligand docking workflows. |
| [Protein Structure Analysis](skills/drug-discovery/structure/protein-structure-analysis/SKILL.md) | Examines structural alignment, geometry, contacts, and pockets. |

### Research Methods

| Skill | Description |
| --- | --- |
| [Biomarker Discovery](skills/research/biomarkers/biomarker-discovery/SKILL.md) | Plans biomarker discovery and validation while guarding against leakage. |
| [Pharmacoepidemiology](skills/research/epidemiology/pharmacoepidemiology/SKILL.md) | Designs observational drug-effect studies and bias assessments. |
| [Real-world Data Cohort Analysis](skills/research/epidemiology/rwd-cohort-analysis/SKILL.md) | Implements cohort, adherence, and survival analyses under a protocol. |
| [ML Research](skills/research/ml/ml-researcher/SKILL.md) | Designs biomedical model experiments and validation. |
| [Risk Stratification Indices](skills/research/risk/risk-stratification-indices/SKILL.md) | Selects and interprets specified comorbidity and risk indices. |
| [Translational Research](skills/research/translation/translational-research/SKILL.md) | Evaluates evidence gates from discovery toward human studies. |

### Payers & Revenue Cycle

| Skill | Description |
| --- | --- |
| [Prior Authorization Clinical Policy](skills/payers/authorization/pa-clinical-policy/SKILL.md) | Organizes evidence against applicable authorization criteria. |
| [Prior Authorization Decision Automation](skills/payers/authorization/pa-decision-automation/SKILL.md) | Designs auditable authorization intake and decision-support pipelines. |
| [Coordination of Benefits](skills/payers/benefits/coordination-of-benefits/SKILL.md) | Reviews payer order and secondary-payment questions. |
| [Claims Analytics](skills/payers/claims/claims-analytics/SKILL.md) | Designs claims-data parsing and analytical screening workflows. |
| [Claims Billing Rules](skills/payers/claims/claims-billing-rules/SKILL.md) | Reviews payer billing rules and potential claim-edit issues. |
| [Provider Denial Workup](skills/payers/denials/provider-denial-workup/SKILL.md) | Analyzes claim denials and prepares evidence-based appeal drafts. |
| [Risk Adjustment](skills/payers/risk-adjustment/risk-adjustment/SKILL.md) | Implements versioned risk-adjustment mapping and scoring pipelines. |
| [Risk Adjustment Strategy](skills/payers/risk-adjustment/risk-adjustment-strategy/SKILL.md) | Plans documentation review and risk-model transition analysis. |

### Quality Measurement

| Skill | Description |
| --- | --- |
| [Quality Measures](skills/quality/measures/quality-measures/SKILL.md) | Implements versioned quality-measure and care-gap calculations. |
| [HEDIS Measure Specification](skills/quality/measures/hedis-measure-specification/SKILL.md) | Interprets measure-specific eligibility, exclusions, and reporting rules. |

### Cloud & Open Data

| Skill | Description |
| --- | --- |
| [AWS ML Architecture](skills/cloud/aws/aws-genai-ml-architect/SKILL.md) | Plans secure, evaluated cloud architectures for healthcare and life-sciences workloads. |
| [RODA Open Data](skills/cloud/aws/roda-open-data/SKILL.md) | Discovers and evaluates AWS-hosted open datasets. |

### Regulatory

| Skill | Description |
| --- | --- |
| [Medical Device Software Compliance](skills/regulatory/devices/medical-device-software-compliance/SKILL.md) | Plans risk-based device software evidence and lifecycle review. |
