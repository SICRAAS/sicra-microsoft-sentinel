# sicra-microsoft-sentinel

Microsoft Sentinel content created by Sicra. Content is offered as-is.

## Repository Structure

| Folder | Description |
|--------|-------------|
| [AutomationRules](./AutomationRules/) | ARM templates for Sentinel automation rules |
| [DataConnectors](./DataConnectors/) | Custom data connectors (ARM/DCR-based) for ingesting third-party logs |
| [Detections](./Detections/) | Scheduled analytics rules (KQL) for threat detection |
| [Notebooks](./Notebooks/) | Jupyter notebooks for threat investigation and hunting |
| [Playbooks](./Playbooks/) | Logic App playbooks for automated response |

## Deployment

Each folder contains its own README with deployment instructions specific to that content type. ARM templates can be deployed via the Azure portal, Azure CLI, or Azure PowerShell.

## Resources

- [Microsoft Sentinel documentation](https://learn.microsoft.com/azure/sentinel/)
- [Microsoft Sentinel GitHub (community)](https://github.com/Azure/Azure-Sentinel)
