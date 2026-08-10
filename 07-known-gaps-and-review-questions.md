# 07 - Known Gaps and Review Questions

## Unknown Business Context
- **Unknown**: `TODO: Requires human confirmation` target user groups, success metrics, and formal process ownership.
- **Unknown**: `TODO: Requires human confirmation` whether this solution is pilot, production, or mixed-mode.

## Unconfirmed Interpretations to Review
- **Interpretation requiring review**: Flow naming suggests parallel solution variants (for example `_MTD` vs date-range generator, multiple `UpdateAdder` topics).
- **Interpretation requiring review**: Copilot component metadata indicates conversational orchestration, but detailed topic authoring logic is not fully present in these exported files.

## Missing Azure Evidence
- **Unknown**: `TODO: Requires human confirmation` Azure AI Search index schema, ingestion pipeline, and data refresh schedule.
- **Unknown**: `TODO: Requires human confirmation` hosting model for HTTP render endpoints (Function App/App Service/container), networking, and security controls.
- **Unknown**: `TODO: Requires human confirmation` secrets/key management approach and rotation policy.

## Missing Document-Generation Evidence
- **Unknown**: `TODO: Requires human confirmation` source code for `/api/render-document` handlers.
- **Unknown**: `TODO: Requires human confirmation` document template sources, merge rules, versioning, and test artifacts.
- **Unknown**: `TODO: Requires human confirmation` output quality checks and fallback behavior when render fails.

## Suspected External Dependencies
- **Confirmed from solution files**: SharePoint Online sites/lists/libraries are runtime dependencies.
- **Confirmed from solution files**: Azure AI Search connector is a runtime dependency.
- **Confirmed from solution files**: External HTTP document-rendering endpoints are runtime dependencies.
- **Unknown**: `TODO: Requires human confirmation` any additional APIs/services used by external components.

## Questions for Rory and Team
1. Which of the visible flows/topics are production-authoritative versus experimental/superseded?
2. What are the approved region/programme taxonomies and data-quality rules?
3. Who owns support for Copilot, flows, SharePoint content, Azure services, and document generation?
4. What non-functional requirements apply (availability, latency, security, audit, retention)?

## Recommended Evidence for Next Pass
- **Azure**: architecture diagram, Bicep/Terraform/ARM exports, App Service/Function configuration extracts (redacted), AI Search index/export details, key vault/reference approach, runbook screenshots.
- **Document generation**: source repository/files, template files, sample request/response payloads (sanitized), deployment config, integration tests, failure logs.
