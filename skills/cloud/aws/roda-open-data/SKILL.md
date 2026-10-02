---
name: roda-open-data
description: Discovers and vets datasets in the Registry of Open Data on AWS and explains verified access options. Use for AWS-hosted open-data discovery, dataset terms, and public S3 access; not for analyzing dataset contents or finding data in unrelated repositories.
---

# Registry of Open Data on AWS

Find datasets appropriate to the requested organism, assay, population, format, region and use. A publicly readable resource is not necessarily unrestricted or suitable for a particular study.

## Discover and verify

- Search the current [Registry of Open Data on AWS](https://registry.opendata.aws/) or its [index](https://registry.opendata.aws/index.ndjson) by name, topic, tags or publisher; use exact dataset details and linked documentation to confirm candidates. Broaden with synonyms if no match exists. Do not assume a bundled script or MCP server is available.
- For each candidate inspect the dataset's description, maintainer, update date/frequency, deprecation notice, individual resource locations, region, access conditions, license and data-use terms. Record the index retrieval date and dataset release/version, and cite the registry page and authoritative terms. Mark absent or unclear fields as unknown; a registry label alone may not describe every resource.
- Determine whether each resource permits anonymous access, requires an account or approval, or uses requester-pays. These conditions can coexist. Controlled-access human data may require authorization, agreements and additional privacy safeguards even if some metadata or files are readable. Verify the applicable policy rather than inferring permission from a successful listing.

## Access responsibly

- Derive bucket, prefix and region from current resource documentation, not memory. Provide an `aws s3 ls` or download example only for a verified S3 resource and known access mode: anonymous public resources may use `--no-sign-request`; requester-pays requires authorized credentials and `--request-payer requester`. Check the current provider instructions if both conditions are stated.
- Warn about request, storage and transfer costs and estimate size where available before large transfers. Preview only an authorized resource and treat a listing as a sample, not the newest or complete contents. A denied listing does not prove that specific objects are inaccessible; consult the provider's instructions.
- For reproducible use, record exact object paths, version IDs where available, checksums, retrieval date and associated reference/annotation release. Do not download data, create charges or upload sensitive data without authorization.

## Output and limits

Return only valid JSON with the keys shown below. Mark absent or unverified fields as `"unknown"` rather than guessing; quote license text only when actually verified, and distinguish unknowns from open access.

```json
{
  "datasets": [
    {
      "name": "...",
      "registry_url": "...",
      "description": "...",
      "maintainer": "...",
      "license_terms_url": "...",
      "access_mode": "...",
      "region": "...",
      "release_or_update_date": "...",
      "index_retrieval_date": "...",
      "caveats": ["..."]
    }
  ],
  "unknowns": ["..."],
  "verified_actions": ["..."],
  "limitations": ["..."],
  "next_steps": ["..."]
}
```

Do not include explanations, commentary, or text outside the JSON. Never claim a search, preview, permission check, or transfer occurred without evidence in `verified_actions`; consult the data steward for ambiguous terms.
