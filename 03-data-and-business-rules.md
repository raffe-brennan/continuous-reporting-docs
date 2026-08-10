# 03 - Data and Business Rules

## Important Data Structures
| Data Object | Material Fields Observed | Relationship | Evidence Path | Status |
|---|---|---|---|---|
| SharePoint update list (`9ca47a73-...`) | `Title`, `ValueNuggets`, `Programme_x002f_Service`, `AreaofPurpose`, `RegionalRelevance`, `AudienceTags`, `KeywordExtraction`, `SupportingLinks`, `ReportingMonth` | Primary source for retrieval and report payload generation | AUContinuousReporting_1_0_1_10/Workflows/AU_Report_Generator_Azure_connect-958E360D-B537-F111-88B5-7C1E5264FAB5.json | Confirmed from solution files |
| SharePoint list for flow-triggered capture | `Programme/Service`, `AreaofPurpose`, `RegionalRelevance`, `ValueNuggets`, `Author`, `KeywordExtraction`, `SupportingLinks` | Created by `ContinuousReporting` flow and then consumed by downstream flows | AUContinuousReporting_1_0_1_10/Workflows/ContinuousReporting-F4FBC7FD-831C-F111-8342-7C1E5264FAB5.json | Confirmed from solution files |
| Report payload JSON | `reportingPeriod`, `audienceQuery`, `sections` arrays (`research`, `foresight`, etc.), item body fields (`RS_body` etc.) | Constructed in flow, sent to child summary flow and HTTP render endpoint | AUContinuousReporting_1_0_1_10/Workflows/AU_Report_Generator_Azure_connect-958E360D-B537-F111-88B5-7C1E5264FAB5.json | Confirmed from solution files |

## Business Rules Visible in Logic
- **Confirmed from solution files**: Date windows are normalized to UTC start/end boundaries before filtering `ReportingMonth`.
- **Confirmed from solution files**: Updates are grouped by programme values (Research, Foresight, Innovation, Skills, Learning, Fellows, Knowledge, Information, Cultural Heritage, Leadership/Operations variants).
- **Confirmed from solution files**: Audience query input is normalized to tags (`#GlobalTD`, `#APACTD`, `#EIMEATD`, `#AmericasTD`, `#DTG`, `#ClientGrowth`) with fallback to `ALL`.
- **Confirmed from solution files**: Similarity flow computes a reporting window from first Friday logic and excludes the current service from search filter.
- **Confirmed from solution files**: AI prompt text includes explicit anti-hallucination instructions (for example, "Do not invent, infer or speculate").

## Validation and Status Logic
- **Confirmed from solution files**: Several workflows are disabled (`StateCode=1`, `StatusCode=2`) while others are active (`StateCode=0`, `StatusCode=1`) (`AUContinuousReporting_1_0_1_10/customizations.xml`).
- **Interpretation requiring review**: Disabled flows may represent superseded or test variants.

## Items Requiring Confirmation
- **Unknown**: `TODO: Requires human confirmation` mapping between SharePoint internal names and business-friendly field names.
- **Unknown**: `TODO: Requires human confirmation` canonical programme taxonomy and accepted values.
- **Unknown**: `TODO: Requires human confirmation` data retention, privacy classification, and records policy for update content.
