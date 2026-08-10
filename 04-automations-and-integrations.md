# 04 - Automations and Integrations

## Main Flows (Grouped)
| Flow | Trigger | Purpose | Major Steps (Grouped) | Inputs / Outputs | Dependencies | Status |
|---|---|---|---|---|---|---|
| `ContinuousReporting` | Skill request | Create a SharePoint update item and return item URL | Validate request schema -> create list item -> respond with link | In: region/service/purpose/value/email/keywords/link. Out: item URL | SharePoint connector, env vars `au_CRSharePoint` and `au_CRList` | Confirmed from solution files |
| `CRaudiencetagging` | New SharePoint item (polling every 5 min) | Auto-tag audience via AI prompt | Trigger on new item -> run AI Builder prompt -> sanitize output -> patch item | In: list item fields. Out: updated SharePoint item | SharePoint + Dataverse connector (AI Builder) | Confirmed from solution files |
| `AU_Report_Generator_Azure_connect` and `_MTD` | Skill request | Build payload, call HTTP document render endpoint, save output file, return name/link | Fetch list window -> split by programme -> build payload JSON -> HTTP POST -> create file -> respond | In: date range/audience (or month-to-date). Out: file name/link (plus summary in one variant) | SharePoint, HTTP endpoint, child flow `CRreportPayload` (connect variant) | Confirmed from solution files |
| `CUazuretopicsummary` and `CRtopfivesimilar` | Skill request | Search and summarize using hybrid retrieval + AI prompt | Build filter -> Azure AI Search semantic hybrid search -> shape results -> AI summary prompt -> respond | In: topic (+service for similarity). Out: summary | Azure AI Search connector + Dataverse connector (AI Builder) | Confirmed from solution files |
| `AU_Report_Fetch` | Skill request | Return most recent report-like file metadata | List files -> filter by filename pattern -> return first match | In: none. Out: filename/link/modified | SharePoint connector | Confirmed from solution files |

## Error Handling Visibility
- **Confirmed from solution files**: Flow responses are typically on success paths only.
- **Interpretation requiring review**: Explicit exception branches and retry strategy are limited in visible definitions.
- **Confirmed from solution files**: Copilot has an `OnError` system topic component (`AUContinuousReporting_1_0_1_10/botcomponents/copilots_header_1c2e0.topic.OnError/botcomponent.xml`).

## Azure and Document Generation Integration Points
- **Confirmed from solution files**: Azure AI Search index `cr-azure-search-index` is queried via `SemanticHybridSearch`.
- **Confirmed from solution files**: External HTTP render endpoints are called from report-generator flows.
- **Unknown**: `TODO: Requires human confirmation` endpoint ownership, auth model, scaling, and SLA.
- **Unknown**: `TODO: Requires human confirmation` document rendering implementation details (Evidence not yet provided).
