## 1. Define the connection settings schema

Connections are stored as [app settings](https://public-developer.central.internal.dynatrace.com/develop/guides/data/store-app-settings.md). Create a JSON schema file in `settings/schemas/` that describes what a connection requires. This guide uses `connection` as the `schemaId`. The components and intents in the following steps reference it. The schema must have:

- `multiObject: true` — multiple connections can exist per environment.
- `ownerBasedAccessControl: true` — users can only manage their own connections.
- `ordered: false` — order has no meaning for connections.
- A schema-level `UNIQUE` constraint on the `name` property, so each connection has a distinct identifier.
- A `SECRET_RESUBMISSION` constraint and `forceSecretResubmission: true` on any non-secret field that influences how secrets are used. For details, see [Use secrets](https://public-developer.central.internal.dynatrace.com/develop/guides/data/store-app-settings.md#use-secrets).

```json title="settings/schemas/connection.schema.json"
{
  "dynatrace": "1",
  "schemaId": "connection",
  "version": "1.0.0",
  "displayName": "My third party service connections",
  "description": "Authentication details for my third party service",
  "summaryPattern": "{name}",
  "multiObject": true,
  "maxObjects": 100,
  "ordered": false,
  "ownerBasedAccessControl": true,
  "properties": {
    "name": {
      "displayName": "Connection name",
      "description": "A unique name for this connection",
      "type": "text",
      "nullable": false,
      "default": "",
      "forceSecretResubmission": false,
      "constraints": [
        {
          "type": "LENGTH",
          "minLength": 1,
          "maxLength": 50,
          "customMessage": "Name has to be between 1 and 50 characters long"
        }
      ]
    },
    "url": {
      "displayName": "URL",
      "description": "The base URL of my third party service (for example, https://myservice.example.com)",
      "type": "text",
      "subType": "url",
      "nullable": false,
      "default": "",
      "forceSecretResubmission": true,
      "constraints": [
        {
          "type": "LENGTH",
          "minLength": 1,
          "maxLength": 100,
          "customMessage": "URL has to be between 1 and 100 characters long"
        },
        {
          "type": "PATTERN",
          "pattern": "^https://.*[^/]$",
          "customMessage": "The URL must start with https:// and must not end with a slash"
        }
      ]
    },
    "token": {
      "displayName": "API token",
      "description": "A secret API token for authentication",
      "type": "secret",
      "nullable": false,
      "default": "",
      "constraints": [
        {
          "type": "LENGTH",
          "minLength": 5,
          "maxLength": 500,
          "customMessage": "Token has to be between 5 and 500 characters long"
        }
      ]
    }
  },
  "schemaConstraints": [
    {
      "type": "UNIQUE",
      "uniqueProperties": ["name"],
      "customMessage": "A connection with the same name already exists. Provide a different name."
    }
  ],
  "constraints": [
    {
      "type": "SECRET_RESUBMISSION",
      "checkAllProperties": false,
      "customMessage": "For security reasons, re-enter the token to save the new configuration."
    }
  ]
}
```

> **Note**
>
> For local development, add a `settings/local-mock-data/values.json` file with sample connection values. See the [local development section of the Store app settings guide](https://public-developer.central.internal.dynatrace.com/develop/guides/data/store-app-settings.md#local-development) for details and the required `@dynatrace-sdk/dt-app-plugin-client-app-settings-v2` plugin (minimum version `0.5.1`).
