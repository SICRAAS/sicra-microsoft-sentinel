# Detections

Scheduled analytics rules for Microsoft Sentinel, written in KQL.

Detection rules query log tables on a defined schedule and create incidents when conditions match. Each rule is stored as a YAML file following the Microsoft Sentinel detection template schema.

## Template Schema Requirements

Each detection YAML must include:

- `id` (GUID)
- `name`
- `description`
- `severity`
- `queryFrequency` and `queryPeriod`
- `triggerOperator` and `triggerThreshold`
- `tactics` (MITRE ATT&CK)
- `relevantTechniques`
- `query` (KQL)
- `entityMappings`

## References

- [Microsoft Sentinel analytics rules](https://learn.microsoft.com/azure/sentinel/detect-threats-custom)
- [Detection template schema](https://github.com/Azure/Azure-Sentinel/wiki/Contribute-to-Sentinel-GitHub-Community-of-Queries)
