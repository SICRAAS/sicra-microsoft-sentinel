# FusionAuth Audit Log — Data Connector

Ingests audit logs from the FusionAuth [Audit Log Search API](https://fusionauth.io/docs/apis/audit-logs) (`GET /api/system/audit-log/search`) into Microsoft Sentinel via a DCR-based custom connector.

| Property | Value |
|----------|-------|
| Author | Sicra AS |
| Version | 1.0.0 |
| Tier | Community |
| Log table | `FusionAuthAuditLog_CL` |
| Solution ID | `azuresentinel.azure-sentinel-solution-fusionauth-auditlog` |

## Overview

Captures administrative actions such as configuration changes, application updates, API key modifications, tenant changes, and other administrative activities.

## Log Table

Events land in `FusionAuthAuditLog_CL`. The DCR stream name is `Custom-FusionAuthAuditLogInput`.

| Column | Type | Description |
|--------|------|-------------|
| TimeGenerated | datetime | When the audit log entry was created |
| AuditLogId | int | Unique audit log ID |
| InsertUser | string | User who performed the action |
| Message | string | Audit log message |
| Reason | string | Reason for the change (if provided) |
| OldValue | string | Previous value before change |
| NewValue | string | New value after change |
| AdditionalData | dynamic | Additional audit log details |

## Prerequisites

1. **FusionAuth instance** with API access
2. **FusionAuth API Key** with read permission for `/api/system/audit-log/search`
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
| Query Window | 5 minutes |
| Rate Limit | 10 QPS |
| Page Size | 500 events |
| Pagination | Offset-based (`startRow` / `numberOfResults`) |
| Time Format | Unix timestamp in milliseconds |
| Retry Count | 3 |
| Timeout | 30 seconds |

## Authentication

API Key authentication. The key is sent in the `Authorization` header as a raw value (no prefix), matching the [FusionAuth API authentication](https://fusionauth.io/docs/apis/authentication#api-key-authentication) format.

## References

- [FusionAuth Audit Log API](https://fusionauth.io/docs/apis/audit-logs)
- [Microsoft Sentinel DCR-based connectors](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)
