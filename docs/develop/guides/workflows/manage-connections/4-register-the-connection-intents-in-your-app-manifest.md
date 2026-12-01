## 4. Register the connection intents in your app manifest

Connection management relies on two reserved add-on intents that the Workflows engine fires when users select **Create new connection** or **Edit connection** in the `AutomationConnectionPicker`. Register both in your app config as [add-on intents](https://public-developer.central.internal.dynatrace.com/develop/guides/navigation/intents/addon-intents.md).

The `edit-connection` intent requires the `dt.settings.object_id` property. It identifies the connection to edit. Both intents accept the optional `dt.settings.schema` property.

Your app also needs the following scopes to read and write connection data through the App Settings API:

```json testable-app-config-json
{
  "environmentUrl": "<Your-Environment-URL>",
  "app": {
    "id": "<Your-App-ID>",
    "name": "<Your-App-Name>",
    "version": "0.0.0",
    "description": "<Your-App-Description>",
    // highlight-start
    "scopes": [
      {
        "name": "app-settings:objects:read",
        "comment": "To read app settings"
      },
      {
        "name": "app-settings:objects:write",
        "comment": "To write app settings"
      },
      {
        "name": "app-settings:objects:admin",
        "comment": "To manage app settings"
      },
      {
        "name": "iam:users:read",
        "comment": "View Identity & Access Management (IAM) Users"
      },
      {
        "name": "iam:groups:read",
        "comment": "View Identity & Access Management (IAM) Groups"
      }
    ],
    "intents": {
      "create-connection": {
        "addonMode": "overlay",
        "description": "Create a new My Service connection",
        "addonConfig": { "size": { "height": 450 } },
        "properties": {
          "dt.settings.schema": {
            "required": false,
            "schema": { "type": "string" }
          }
        }
      },
      "edit-connection": {
        "addonMode": "overlay",
        "description": "Edit an existing My Service connection",
        "addonConfig": { "size": { "height": 520 } },
        "properties": {
          "dt.settings.schema": {
            "required": false,
            "schema": { "type": "string" }
          },
          "dt.settings.object_id": {
            "required": true,
            "schema": { "type": "string" }
          }
        }
      }
    },
    "settings": {
      "my-third-party-connection-management": {
        "name": "My third party service connections",
        "description": "Authentication details for my third party service",
        "schemaIds": ["connection"]
      }
    }
    // highlight-end
  }
}
```

### Wire up the create and edit intent routes

Register a route for each intent in your app root. `ConnectionSettingFormIntent` reads the intent payload, saves or updates the connection, and closes the overlay when the user confirms or cancels. You don't need to wire up the add-on lifecycle or the App Settings client yourself.

```tsx title="ui/app/intents/CreateConnectionIntent.tsx" untestable
import { ConnectionSettingFormIntent } from '@dynatrace/connectors-management';
import { resolveAddon } from '@dynatrace-sdk/addons';
import { MyThirdPartyServiceConnectionForm } from '../components/MyThirdPartyServiceConnectionForm';
import React from 'react';

export const CreateConnectionIntent = () => (
  <ConnectionSettingFormIntent onClose={resolveAddon} schemaId="connection">
    {({ mode }) => <MyThirdPartyServiceConnectionForm mode={mode} />}
  </ConnectionSettingFormIntent>
);
```

For the edit intent, read the connection ID from the intent payload and pass it to `ConnectionSettingFormIntent`:

```tsx title="ui/app/intents/EditConnectionIntent.tsx" untestable
import { ConnectionSettingFormIntent } from '@dynatrace/connectors-management';
import { resolveAddon } from '@dynatrace-sdk/addons';
import { getIntent } from '@dynatrace-sdk/navigation';
import { MyThirdPartyServiceConnectionForm } from '../components/MyThirdPartyServiceConnectionForm';
import React from 'react';

export const EditConnectionIntent = () => {
  const intent = getIntent();
  const objectId: unknown = intent?.getProperty('dt.settings.object_id');

  if (typeof objectId !== 'string' || !objectId) {
    return null;
  }

  return (
    <ConnectionSettingFormIntent onClose={resolveAddon} schemaId="connection" connectionId={objectId}>
      {({ mode }) => <MyThirdPartyServiceConnectionForm mode={mode} />}
    </ConnectionSettingFormIntent>
  );
};
```

Add both routes in your app root. The sample uses `react-router`. Render `App` inside a `BrowserRouter` with `basename="ui"`:

```tsx title="ui/app/App.tsx" untestable
import { CreateConnectionIntent } from './intents/CreateConnectionIntent';
import { EditConnectionIntent } from './intents/EditConnectionIntent';
import React from 'react';
import { Route, Routes } from 'react-router';

export const App = () => {
  return (
    <Routes>
      <Route path="/intent/create-connection" element={<CreateConnectionIntent />} />
      <Route path="/intent/edit-connection" element={<EditConnectionIntent />} />
    </Routes>
  );
};
```
