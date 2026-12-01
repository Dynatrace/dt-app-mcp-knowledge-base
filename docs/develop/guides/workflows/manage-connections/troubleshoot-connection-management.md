## Troubleshoot connection management

### The overview shows "Connections cannot be displayed: owner is missing"

The schema doesn't turn on owner-based access control. Add `"ownerBasedAccessControl": true` to the schema in `settings/schemas/`, redeploy the app, and reload the page.

### Saving an edited connection fails with a "re-enter the token" message

The `url` property has `forceSecretResubmission: true`, so the schema's `SECRET_RESUBMISSION` constraint requires users to enter the token again after changing the URL. Make sure your form's validation matches this behavior, as in the `validate` rule in [step 2](#2-build-the-connection-form). Users can then save the connection after they re-enter the token.

Set `forceSecretResubmission: true` only on fields that influence how the secret is used. For details, see [Use secrets](https://public-developer.central.internal.dynatrace.com/develop/guides/data/store-app-settings.md#use-secrets).

### Users see "You'll need some additional permissions to create connections"

The user doesn't have the `app-settings:objects:write` permission for the connection schema. The dialog lists the missing permission, and users can copy the details and share them with their administrator. Administrators then grant the permission.

Also check that your app config requests the `app-settings:objects:read`, `app-settings:objects:write`, and `app-settings:objects:admin` scopes, as in [step 4](#4-register-the-connection-intents-in-your-app-manifest).

To reproduce this state locally, in the `settings/local-mock-data/permissions.json` file, set `"granted": "false"` for `app-settings:objects:write`. See [Use local permissions](https://public-developer.central.internal.dynatrace.com/develop/guides/data/store-app-settings.md#use-local-permissions).

### The edit overlay is empty

`EditConnectionIntent` renders nothing when the intent has no `dt.settings.object_id` property. Check that the `edit-connection` intent in your app config declares `dt.settings.object_id` with `"required": true`, and that the caller passes the connection ID.

### Users see "This connection has not been shared with you"

The edit overlay shows this message when it can't load the connection. Typically, the connection owner hasn't shared the connection with the user. Ask the owner to share it. For details, see [Access control](#access-control).
