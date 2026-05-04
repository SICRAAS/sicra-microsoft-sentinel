# Hetzner Cloud Actions — Data Connector

Ingests Hetzner Cloud action/audit log events into Microsoft Sentinel via a DCR-based custom connector.

| Property | Value |
|----------|-------|
| Author | Sicra AS |
| Version | 1.0.0 |
| Tier | Community |
| Log table | `HetznerCloudActions_CL` |
| Solution ID | `azuresentinel.azure-sentinel-solution-hetznercloud-actions` |

## Overview

A single connector with 7 pollers covering all Hetzner Cloud resource action endpoints. Designed for Kubernetes and data lake infrastructure monitoring.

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

## Prerequisites

1. **Hetzner Cloud API Token** — project-scoped, created in the [Hetzner Console](https://console.hetzner.cloud/) under **Security** and **API Tokens**
2. A single token covers all 7 resource types
3. Microsoft Sentinel enabled on a Log Analytics workspace
4. Contributor or Microsoft Sentinel Contributor role on the target resource group

## Deployment

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file mainTemplate.json \
  --parameters workspace=<workspace-name>
```

## Polling Configuration

| Setting | Value |
|---------|-------|
| Query Window | 10 minutes |
| Rate Limit | 1 QPS per poller |
| Page Size | 50 (Hetzner max) |
| Pagination | NextPageToken (`meta.pagination.next_page`) |
| Retry Count | 3 |
| Timeout | 30 seconds |

## Authentication

Bearer token authentication. The API token is sent in the `Authorization: Bearer <token>` header.

## Known Limitations

- **90-day retention**: Hetzner retains actions for 90 days only.
- **No actor/user info**: Action records do not include who performed the action.
- **No time-based filtering**: The Hetzner actions API does not support filtering by timestamp; the connector fetches all available actions per cycle.

## References

- [Hetzner Cloud API — Actions](https://docs.hetzner.cloud/#actions)
- [Microsoft Sentinel DCR-based connectors](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)
