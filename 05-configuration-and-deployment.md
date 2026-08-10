# 05 - Configuration and Deployment

## Configuration Inventory
| Configuration Area | What Is Visible | Evidence Path | Status |
|---|---|---|---|
| Connection references | 12 references for SharePoint, Dataverse, Azure AI Search | AUContinuousReporting_1_0_1_10/customizations.xml | Confirmed from solution files |
| Environment variables | `au_CRSharePoint` (`dataset`) and `au_CRList` (`table`, child of `au_CRSharePoint`) | AUContinuousReporting_1_0_1_10/environmentvariabledefinitions/*/environmentvariabledefinition.xml | Confirmed from solution files |
| Embedded defaults in flows | Default SharePoint URLs/list IDs and folder paths appear in multiple flow definitions | AUContinuousReporting_1_0_1_10/Workflows/*.json | Confirmed from solution files |
| AI model configuration | Prompt and model metadata included in solution export | AUContinuousReporting_1_0_1_10/customizations.xml | Confirmed from solution files |

## Import/Deployment Considerations
- **Confirmed from solution files**: This is unmanaged (`<Managed>0`), so target environment changes are editable post-import (`AUContinuousReporting_1_0_1_10/solution.xml`).
- **Confirmed from solution files**: Several flows depend on specific SharePoint list IDs and library paths embedded in JSON.
- **Confirmed from solution files**: Azure AI Search connection reference `new_sharedazureaisearch_79ad4` must resolve in target.
- **Confirmed from solution files**: Some workflows are disabled and may require activation decisions after import.

## Required Post-Deployment Checks
1. **Confirmed from solution files**: Bind all connection references to valid target connections.
2. **Confirmed from solution files**: Set environment variable values for target SharePoint site/list.
3. **Confirmed from solution files**: Validate SharePoint lists/libraries and required columns exist.
4. **Confirmed from solution files**: Validate external HTTP endpoint configuration securely.
5. **Interpretation requiring review**: Confirm which flow variants should be active (for example MTD vs date-range variants).

## Visible Deployment Risks
- **Confirmed from solution files**: HTTP actions include secret-bearing endpoint query parameters in flow definitions.
- **Confirmed from solution files**: Hard-coded list IDs/paths may break across environments if structures differ.
- **Unknown**: `TODO: Requires human confirmation` release pipeline, ALM tooling, and approval gates.
- **Unknown**: `TODO: Requires human confirmation` rollback process and configuration drift controls.
