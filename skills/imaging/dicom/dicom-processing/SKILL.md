---
name: dicom-processing
description: Organizes, de-identifies, and converts DICOM imaging objects to analysis formats or BIDS. Use for image metadata and format handling, not radiology preprocessing or clinical interpretation.
---

# DICOM Processing

## Decide and inventory

- Establish the authorized use, data access and release scope, target format, modality, and required longitudinal links. Inventory DICOM objects by study, series, SOP class, and instance; don't assume filenames, extensions, or one series equal one volume. Note enhanced multiframe, localizers, non-image objects, missing slices, duplicate instances, and compressed transfer syntaxes.
- Record input provenance and checksums, converter and library versions, configuration, and the intended BIDS specification and validator version if relevant. Keep raw data read-only and identifiers and mapping tables in access-controlled storage, not logs or filenames.

## Protect and convert

1. Select an institution-approved implementation of the DICOM PS3.15 confidentiality profile and applicable options, based on the recipient and intended use. Define handling for private attributes, free text, sequences, dates, structured reports, encapsulated documents, overlays and graphics, and derived files. Removing a few tags is not de-identification.
2. Remap applicable instance, series, study and referenced UIDs consistently across the complete release, preserving relationships and file-meta consistency; don't replace class or transfer-syntax UIDs indiscriminately. If dates are shifted, use an approved consistent subject-level policy and protect the linkage key.
3. Assess pixel-burned text for every modality and relevant object type, not just ultrasound. Use detection and redaction as appropriate, with human visual review; OCR alone can miss identifiers. Assess facial reconstruction risk and defacing when needed. Inspect sidecars, filenames and logs as well. Escalate uncertain or unsupported objects rather than silently releasing them.
4. For conversion, identify intended image series and use a version-pinned converter such as dcm2niix with a non-identifying output naming scheme. Review the installed version's options rather than assuming defaults. Metadata-only DICOM inspection can use pydicom; pixel decoding may need additional codecs. Preserve source-to-output mapping securely.
5. Inspect output count, dimensions, orientation, voxel spacing, affine and qform/sform, intensities and acquisition metadata against the source, including slice ordering, variable spacing, multi-frame images and diffusion gradients where relevant. Conversion may split or combine outputs; investigate discrepancies and visually check representative cases.
6. If BIDS is requested, assign pseudonymous subject/session labels and modality-specific suffixes and required metadata under the chosen BIDS version. A converter's JSON sidecar alone does not make a BIDS dataset. Run the pinned validator and review warnings and privacy risks.

## Output and limits

Return only valid JSON with the top-level keys shown below. Distinguish planned from completed work via each step's `status` and the overall `execution_status`; report `qc_findings` and `output_mapping` only for work actually performed.

```json
{
  "inventory": [
    {
      "study": "...",
      "series": "...",
      "sop_class": "...",
      "instance_count": "...",
      "notes": "..."
    }
  ],
  "steps": [
    {
      "step": "...",
      "status": "planned",
      "details": "..."
    }
  ],
  "settings": {
    "deidentification_profile": "...",
    "converter": "...",
    "versions": ["..."],
    "bids_version": "..."
  },
  "output_mapping": [
    {
      "source": "...",
      "output": "..."
    }
  ],
  "qc_findings": ["..."],
  "failures": ["..."],
  "residual_privacy_risks": ["..."],
  "execution_status": "...",
  "missing_inputs": ["..."],
  "review_required": true
}
```

Privacy or release approval requires a qualified human and institutional policy; do not claim regulatory compliance or diagnostic validity. Do not include explanations, commentary, or text outside the JSON.
