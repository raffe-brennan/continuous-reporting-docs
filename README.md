# AU Continuous Reporting - First-Draft Technical Documentation

## Purpose and Current Scope
- **Confirmed from solution files**: This workspace contains an unpacked unmanaged Power Platform solution named **AUContinuousReporting** version **1.0.1.10** with publisher prefix `au` (`AUContinuousReporting_1_0_1_10/solution.xml`).
- **Confirmed from solution files**: The solution primarily contains Copilot Studio assets, Power Automate cloud flows, AI Builder model configurations, environment variables, and connection references (`AUContinuousReporting_1_0_1_10/customizations.xml`).
- **Unknown**: Full business scope outside this Power Platform export.
- **Unknown**: Azure implementation details and standalone document-generation component implementation.

## High-Level Architecture
- **Confirmed from solution files**: Copilot topics/actions invoke Power Automate flows via botcomponent-to-workflow links (`AUContinuousReporting_1_0_1_10/Assets/botcomponent_workflowset.xml`).
- **Confirmed from solution files**: Flows read/write SharePoint list and document library content (`AUContinuousReporting_1_0_1_10/Workflows/*.json`).
- **Confirmed from solution files**: Flows call AI Builder prompts and Azure AI Search connector operations (`AUContinuousReporting_1_0_1_10/Workflows/CUazuretopicsummary-47814575-4C7E-F111-AB0F-7C1E5264FAB5.json`, `AUContinuousReporting_1_0_1_10/Workflows/CRtopfivesimilar-D6A74667-787E-F111-AB0F-7CED8DB7F44A.json`).
- **Confirmed from solution files**: Two report-generation flows call external HTTP endpoints for document rendering (`AUContinuousReporting_1_0_1_10/Workflows/AU_Report_Generator_Azure_connect-958E360D-B537-F111-88B5-7C1E5264FAB5.json`, `AUContinuousReporting_1_0_1_10/Workflows/AU_Report_Generator_Azure_MTD-DAAF95DF-AB3E-F111-88B5-7C1E5264FAB5.json`).

## Main Components
- **Confirmed from solution files**: 10 workflows, 54 botcomponents, 9 AI models, 2 environment variable definitions, 1 Dataverse table-search configuration (`AUContinuousReporting_1_0_1_10/customizations.xml`, `AUContinuousReporting_1_0_1_10/botcomponents`, `AUContinuousReporting_1_0_1_10/dvtablesearchs`).

## Documentation Status
- **Confirmed from solution files**: This pack is a first draft from currently available evidence only.
- **Interpretation requiring review**: Some inferred behavior (for example, end-to-end business process intent) should be validated with Rory.
- **Unknown**: `TODO: Requires human confirmation` for missing Azure and document-generation evidence.

## Recommended Reading Order
1. 01-solution-architecture.md
2. 02-component-inventory.md
3. 04-automations-and-integrations.md
4. 03-data-and-business-rules.md
5. 05-configuration-and-deployment.md
6. 06-operations-and-support.md
7. 07-known-gaps-and-review-questions.md
