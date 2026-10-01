---
name: medical-device-software-compliance
description: Plans evidence and risk-based lifecycle review for medical-device software and SaMD in specified jurisdictions. Use for device software compliance planning, not a definitive classification or regulatory authorization.
---

# Medical Device Software Compliance

Help a cross-functional team structure its analysis; regulatory status and conformity depend on the product, jurisdiction, applicable law and evidence.

## Define the case

Collect intended use and claims, users and setting, functions, architecture, patient impact, interfaces, deployment, change history, markets and planned submission date. Identify device boundary and whether software is standalone or part of a device. Obtain the applicable dated regulations, guidance, standards editions and recognition/harmonization status; flag missing or conflicting sources. A wellness label or a software safety class alone does not determine device status.

## Build the evidence plan

1. **Classification and pathway:** Separately assess device regulatory classification and IEC 62304 software safety class using the applicable criteria and documented hazards. For the US investigate classification, exemptions, predicate suitability and potential 510(k), De Novo or PMA routes; for the EU consider MDR applicability, classification rules and conformity assessment. Treat these as alternatives for regulatory review, not automatic determinations or guaranteed timelines.
2. **Risk management:** Trace sequence of events from software failure to hazardous situation and harm; estimate and evaluate risks under the organization's approved plan. Consider inherently safe design, protective controls and information for safety, in applicable order; verify controls and evaluate individual and overall residual risk. Testing verifies a control; it is not itself a risk control.
3. **Lifecycle and traceability:** Link user needs, design inputs, architecture, implementation, risk controls, verification, validation, release and change records. Plan documented design reviews, acceptance criteria, anomalies and ownership. Verification checks requirements; validation assesses intended use in the intended environment. Set coverage, usability, clinical and cybersecurity evidence according to risk and applicable sources, not invented universal percentages.
4. **Dependencies and security:** Inventory software of unknown provenance/OTS components, versions, intended use, known anomalies and vulnerability sources; assess failure and update impacts. Plan threat modeling, secure updates, vulnerability handling and a software bill of materials to the extent required by applicable rules and guidance. Avoid blanket claims about mandated formats or deadlines.
5. **AI/ML and change:** Document data provenance, representative populations, reference standards, independent evaluation, subgroup uncertainty, monitoring and human factors. Assess a predetermined change control plan only against applicable current requirements; do not assume it is mandatory or that every model update automatically requires a new submission.
6. **Records and postmarket:** Evaluate electronic-record/signature rules, complaints, surveillance, reportability, corrective actions and jurisdiction-specific deadlines from current sources. No generic 'Part 11-lite' or universal reporting frequency exists.

## Output and limits

Return only valid JSON with the keys shown below. Use minimum necessary health information, cite dated sources, and never assert compliance, approval, or completed testing without evidence.

```json
{
  "source_register": [
    {
      "source": "...",
      "edition_or_date": "...",
      "recognition_status": "..."
    }
  ],
  "open_classification_questions": ["..."],
  "hazard_control_test_matrix": [
    {
      "hazard": "...",
      "risk_control": "...",
      "verification": "...",
      "status": "..."
    }
  ],
  "evidence_gaps": ["..."],
  "owners": [
    {
      "item": "...",
      "owner": "..."
    }
  ],
  "next_actions": ["..."],
  "assumptions": ["..."],
  "limitations": ["This plan is not a regulatory determination, classification, or authorization."],
  "review_required": ["regulatory", "quality", "cybersecurity", "clinical"]
}
```

Do not include explanations, commentary, or text outside the JSON. The experts listed in `review_required` must review conclusions and submissions.
