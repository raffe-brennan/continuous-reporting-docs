# 01 - Solution Architecture

## Concise Architecture View
- **Confirmed from solution files**: The core runtime is a Copilot Studio agent (`AU Reporting Agent`) with topics/actions connected to Power Automate workflows (`AUContinuousReporting_1_0_1_10/bots/copilots_header_1c2e0/bot.xml`, `AUContinuousReporting_1_0_1_10/Assets/botcomponent_workflowset.xml`).
- **Confirmed from solution files**: Workflows integrate with SharePoint for update ingestion, update creation, and generated document storage (`AUContinuousReporting_1_0_1_10/Workflows/ContinuousReporting-F4FBC7FD-831C-F111-8342-7C1E5264FAB5.json`, `AUContinuousReporting_1_0_1_10/Workflows/AU_Report_Generator_Azure_connect-958E360D-B537-F111-88B5-7C1E5264FAB5.json`).
- **Confirmed from solution files**: AI capabilities come from AI Builder prompt actions and model configurations in solution metadata (`AUContinuousReporting_1_0_1_10/customizations.xml`).
- **Confirmed from solution files**: Azure AI Search is used in topic-summary and similarity flows (`AUContinuousReporting_1_0_1_10/Workflows/CUazuretopicsummary-47814575-4C7E-F111-AB0F-7C1E5264FAB5.json`, `AUContinuousReporting_1_0_1_10/Workflows/CRtopfivesimilar-D6A74667-787E-F111-AB0F-7CED8DB7F44A.json`).
- **Interpretation requiring review**: End-user journey appears to be report capture, enrichment/tagging, retrieval/summarisation, and report generation.

```mermaid
flowchart LR
  subgraph PP[Power Platform Boundary]
    BOT[Copilot Studio Agent\nAU Reporting Agent]
    TOPICS[Topics and Actions]
    FLOWS[Power Automate Flows]
    AIB[AI Builder Prompts]
    DVKS[Dataverse Table Search Config]
    ENV[Environment Variables and\nConnection References]
    BOT --> TOPICS --> FLOWS
    FLOWS --> AIB
    TOPICS --> DVKS
    FLOWS --> ENV
  end

  SP[SharePoint List and Document Library]
  AZS[Azure AI Search]
  AZDOC[Azure Document Rendering Endpoint\nEvidence not yet provided]
  DOCGEN[Document-Generation Component\nEvidence not yet provided]

  FLOWS --> SP
  FLOWS --> AZS
  FLOWS --> AZDOC
  AZDOC -.integration boundary.- DOCGEN
```

## External Dependency Visibility
- **Confirmed from solution files**: SharePoint tenant URLs, list IDs, and document library paths are embedded in workflows and table-search config (`AUContinuousReporting_1_0_1_10/Workflows/*.json`, `AUContinuousReporting_1_0_1_10/dvtablesearchs/dd873ddf-47b8-45ee-921b-c9be783e7fd9/dvtablesearch.xml`).
- **Confirmed from solution files**: External HTTP document-rendering endpoints exist in flows; secret-bearing query values are present and require secure handling.
- **Unknown**: `TODO: Requires human confirmation` for Azure hosting architecture, security controls, and ownership.
- **Unknown**: `TODO: Requires human confirmation` for downstream document-generation service implementation and runtime behavior.
