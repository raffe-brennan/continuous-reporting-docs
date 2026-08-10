# 02 - Component Inventory

| Name / Group | Component Type | Apparent Purpose | Dependencies | Evidence Path | Status |
|---|---|---|---|---|---|
| AUContinuousReporting v1.0.1.10 | Power Platform unmanaged solution | Solution container for bot + flows + AI model config | Dataverse solution framework | AUContinuousReporting_1_0_1_10/solution.xml | Confirmed from solution files |
| AU Reporting Agent | Copilot Studio bot | User interaction layer for reporting use cases | Topics/actions, flows, knowledge source | AUContinuousReporting_1_0_1_10/bots/copilots_header_1c2e0/bot.xml | Confirmed from solution files |
| 54 botcomponents (grouped) | Copilot Studio components | Topics/actions/system topics, knowledge source, variables, test utterances | Bot runtime, workflow links, AI models | AUContinuousReporting_1_0_1_10/botcomponents/*/botcomponent.xml | Confirmed from solution files |
| 10 cloud flows | Power Automate workflows | Create updates, enrich tags, search/summarize, report/doc generation | SharePoint, Dataverse connector, Azure AI Search, HTTP endpoint | AUContinuousReporting_1_0_1_10/Workflows/*.json | Confirmed from solution files |
| 9 AI models | AI Builder model configs | Classification, keyword extraction, summarization, similarity checks | Dataverse + AI Builder runtime | AUContinuousReporting_1_0_1_10/customizations.xml | Confirmed from solution files |
| 2 env var definitions | Environment variable definitions | Parameterize SharePoint dataset and list/table | SharePoint connector | AUContinuousReporting_1_0_1_10/environmentvariabledefinitions/*/environmentvariabledefinition.xml | Confirmed from solution files |
| 12 connection references | Connection references | Bind flows and bot actions to connectors | SharePoint, Dataverse, Azure AI Search connectors | AUContinuousReporting_1_0_1_10/customizations.xml | Confirmed from solution files |
| Continuous Reporting Testing | Dataverse table search / knowledge source | Knowledge retrieval from SharePoint list | Connection reference to SharePoint | AUContinuousReporting_1_0_1_10/dvtablesearchs/dd873ddf-47b8-45ee-921b-c9be783e7fd9/dvtablesearch.xml | Confirmed from solution files |

## Presence/Absence Check
- **Confirmed from solution files**: No Dataverse custom entity export in `<Entities>` section (`AUContinuousReporting_1_0_1_10/customizations.xml`).
- **Confirmed from solution files**: No roles exported in `<Roles>` section (`AUContinuousReporting_1_0_1_10/customizations.xml`).
- **Interpretation requiring review**: Existing data model appears SharePoint-led with Dataverse mainly for solution metadata/AI assets.
- **Unknown**: `TODO: Requires human confirmation` for Power Apps presence outside this export scope.
- **Unknown**: `TODO: Requires human confirmation` for custom connector usage outside visible `connectorid` values.
