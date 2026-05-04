# DataConnectors

Custom Microsoft Sentinel data connectors created by Sicra AS. Each connector uses a DCR-based (Data Collection Rule) ARM template compatible with the Sentinel content hub.

## Deployment

Deploy a connector by running the ARM template in the connector's folder:

```bash
az deployment group create \
  --resource-group <resource-group> \
  --template-file <connector-folder>/mainTemplate.json \
  --parameters workspace=<workspace-name>
```

Or simply open the **Azure Portal** and search **Deploy a custom template**, then upload the template and fill in the relevant information.

## Template Structure

Each connector folder contains a `mainTemplate.json` following the Microsoft Sentinel solution schema. The template provisions:

- Data connector definition
- Data Collection Rule (DCR) and DCR endpoint
- Log Analytics custom table
- Content metadata
