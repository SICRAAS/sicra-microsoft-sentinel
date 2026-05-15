# Hetzner Cloud Actions - Data Connector

Ingests Hetzner Cloud action and audit log events into Microsoft Sentinel through a solution package that includes a customizable connector definition, a DCR-backed ingestion pipeline, and seven REST pollers.

| Property | Value |
|----------|-------|
| Author | Sicra AS |
| Version | 1.0.0 |
| Tier | Community |
| Log table | `HetznerCloudActions_CL` |
| Solution ID | `azuresentinel.azure-sentinel-solution-hetznercloud-actions` |

## Overview

The solution exposes a single Hetzner Cloud Actions connector in Microsoft Sentinel, but the connection package provisions seven `RestApiPoller` connectors behind the scenes. It also defines the `HetznerCloudActions_CL` custom table and the `HetznerCloudActionsDCR` data collection rule.

| Resource Type | API Endpoint | Example Commands |
|---------------|-------------|------------------|
| Servers | `GET /v1/servers/actions` | `start_server`, `stop_server`, `shutdown_server`, `create_server`, `delete_server`, `rebuild_server`, `change_server_type`, `enable_backup` |
| Firewalls | `GET /v1/firewalls/actions` | `set_firewall_rules`, `apply_to_resources`, `remove_from_resources` |
| Networks | `GET /v1/networks/actions` | `add_subnet`, `delete_subnet`, `add_route`, `delete_route`, `change_ip_range`, `change_protection` |
| Load Balancers | `GET /v1/load_balancers/actions` | `add_target`, `remove_target`, `add_service`, `delete_service`, `change_type`, `attach_to_network` |
| Volumes | `GET /v1/volumes/actions` | `attach_volume`, `detach_volume`, `resize_volume`, `change_protection` |
| Floating IPs | `GET /v1/floating_ips/actions` | `assign`, `unassign`, `change_dns_ptr`, `change_protection` |
| Certificates | `GET /v1/certificates/actions` | `retry` |

All actions share the same schema. The `Resources` column identifies the affected resource type and ID.

## Template Contents

The `mainTemplate.json` package includes these major components:

- A `DataConnector` content template for the customizable connector definition
- A `ResourcesDataConnector` content template for seven `RestApiPoller` connections
- A `HetznerCloudActionsDCR` data collection rule
- A `HetznerCloudActions_CL` custom Log Analytics table
- Solution and metadata resources for Microsoft Sentinel content hub packaging

## Log Table

Events land in `HetznerCloudActions_CL`. The DCR stream name is `Custom-HetznerCloudActionsInput`.

| Column | Type | Description |
|--------|------|-------------|
| TimeGenerated | datetime | When the action started (from `started`) |
| ActionId | int | Unique action ID (globally unique within a project) |
| Command | string | Action command (e.g., `start_server`, `set_firewall_rules`) |
| Status | string | `running`, `success`, or `error` |
| Started | datetime | When the action started |
| Finished | datetime | When the action completed (null if still running) |
| Progress | int | Completion percentage (0–100) |
| Resources | dynamic | Array of affected resources: `[{"id": 42, "type": "server"}]` |
| ErrorCode | string | Error code if the action failed |
| ErrorMessage | string | Error message if the action failed |

The DCR transform converts Hetzner's raw fields into the table schema and only writes records that started or finished within the last 7 days.

## Prerequisites

1. **Hetzner Cloud API Token** — project-scoped, created in the [Hetzner Console](https://console.hetzner.cloud/) under **Security** and **API Tokens**
2. A single token covers all 7 resource types
3. Microsoft Sentinel enabled on a Log Analytics workspace
4. Contributor or Microsoft Sentinel Contributor role on the target resource group

## Template Parameters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `workspace` | Yes | None | Log Analytics workspace name where Microsoft Sentinel is enabled |
| `workspace-location` | No | Resource group location | Azure region used for the solution resources |
| `subscription` | No | Current subscription | Subscription ID used when building the data collection endpoint resource ID |
| `resourceGroupName` | No | Current resource group | Resource group name used when building the data collection endpoint resource ID |
| `location` | No | Resource group location | Compatibility parameter kept to satisfy ARM TTK; the template uses `workspace-location` for deployed resources |

## Deployment

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file mainTemplate.json \
  --parameters workspace=<workspace-name> \
               workspace-location=<azure-region> \
               subscription=<subscription-guid> \
               resourceGroupName=<sentinel-resource-group>
```

Use the default values for `subscription`, `resourceGroupName`, and `workspace-location` when the workspace and supporting resources live in the current subscription and resource group.

After the ARM deployment completes:

1. Open Microsoft Sentinel and go to **Data connectors**.
2. Open **Hetzner Cloud Actions**.
3. Enter the Hetzner API token in the `HetznerAPIToken` field.
4. Select **Connect** to create the seven poller connections.

The connection template parameters `connectorDefinitionName` and `dcrConfig` are platform-populated. Do not pass them manually.

The DCR references a data collection endpoint resource ID built from `subscription`, `resourceGroupName`, and `workspace`. If your data collection endpoint naming does not follow that convention, update `dataCollectionEndpointId` in `mainTemplate.json` before deployment.

## Polling Configuration

| Setting | Value |
|---------|-------|
| Query Window | 10 minutes |
| Rate Limit | 1 QPS per poller |
| Page Size | 50 (Hetzner max) |
| Pagination | NextPageToken (`meta.pagination.next_page`) |
| Retry Count | 3 |
| Timeout | 30 seconds |
| Output Stream | `Custom-HetznerCloudActionsInput` |
| Ingestion Filter | Only actions from the last 7 days are written to `HetznerCloudActions_CL` |

## Authentication

Each `RestApiPoller` uses API key authentication with the `Authorization` header and the `Bearer` identifier. The same `HetznerAPIToken` secure parameter is reused across all seven pollers.

## Built-in Sentinel Queries

The connector definition ships with these sample queries in the Microsoft Sentinel UI:

- All recent actions
- Failed actions
- Actions by command type
- Actions by resource type
- Server power events
- Firewall rule changes

## Known Limitations

- **90-day retention**: Hetzner retains actions for 90 days only.
- **No actor/user info**: Action records do not include who performed the action.
- **No API-side time filtering**: The Hetzner actions API does not support filtering by timestamp. The pollers page through available actions, and the DCR transform keeps only the last 7 days in the Log Analytics table.

## References

- [Hetzner Cloud API - Actions](https://docs.hetzner.cloud/#actions)
- [Microsoft Sentinel DCR-based connectors](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)
