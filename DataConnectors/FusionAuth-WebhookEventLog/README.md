# FusionAuth Webhook Event Log — Data Connector

Ingests webhook event logs from the FusionAuth [Webhook Event Log Search API](https://fusionauth.io/docs/apis/webhook-event-logs) (`GET /api/system/webhook-event-log/search`) into Microsoft Sentinel via a DCR-based custom connector.

| Property | Value |
|----------|-------|
| Author | Sicra AS |
| Version | 1.0.0 |
| Tier | Community |
| Log table | `FusionAuthWebhookEventLog_CL` |
| Solution ID | `azuresentinel.azure-sentinel-solution-fusionauth-webhookeventlog` |
| Minimum FusionAuth version | 1.53.0 |

## Overview

Captures user activity events including:

- `user.login.success` / `user.login.failed` — Sign-in events
- `user.create` / `user.update` / `user.delete` — User lifecycle
- `user.registration.create` / `user.registration.update` — App registrations
- `user.password.reset.*` / `user.password.update` — Password events
- `user.two-factor.method.add` / `user.two-factor.method.remove` — MFA changes
- `user.email.verified` / `user.identity.verified` — Verification events
- `jwt.refresh` / `jwt.refresh-token.revoke` — Token events
- [Many more event types](https://fusionauth.io/docs/extend/events-and-webhooks/events)

## Log Table

Events land in `FusionAuthWebhookEventLog_CL`. The DCR stream name is `Custom-FusionAuthWebhookEventLogInput`.

| Column | Type | Description |
|--------|------|-------------|
| TimeGenerated | datetime | When the event was created |
| EventLogId | string | Unique event log ID (UUID) |
| EventType | string | Event type (e.g., `user.login.success`) |
| EventResult | string | Result: Running, Succeeded, or Failed |
| EventPayload | dynamic | Full event request payload |
| LinkedObjectId | string | Associated object ID (varies by event type) |
| FailedAttempts | int | Number of failed webhook delivery attempts |
| SuccessfulAttempts | int | Number of successful webhook delivery attempts |
| LastAttemptInstant | datetime | When the last delivery attempt was made |
| Sequence | long | Auto-incremented sequence number |
| Attempts | dynamic | Array of delivery attempt details |
| AdditionalData | dynamic | Additional event log details |

## Prerequisites

1. **FusionAuth instance** v1.53.0 or later with API access
2. **FusionAuth API Key** with read permission for `/api/system/webhook-event-log/search`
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

- [FusionAuth Webhook Event Log API](https://fusionauth.io/docs/apis/webhook-event-logs)
- [FusionAuth event types](https://fusionauth.io/docs/extend/events-and-webhooks/events)
- [Microsoft Sentinel DCR-based connectors](https://learn.microsoft.com/azure/sentinel/create-codeless-connector)
