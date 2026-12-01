If your app integrates with a third-party service such as Slack, Jira, or ServiceNow, users need a way to authenticate to that service. With connections, users store reusable sets of credentials under a name. Workflow actions reference a connection by name, so they never handle raw secrets. Only your connection form handles a secret, while the user enters it.

This guide shows you how to add connection management to your app with the [`@dynatrace/connectors-management`](https://www.npmjs.com/package/@dynatrace/connectors-management) package. You will:

1. Define the schema that describes a connection.
2. Build the connection form.
3. Show a connections overview in your app.
4. Register the intents that open the connection form.
5. Use the connections in a workflow action.

> **Tip**
>
> Already have a connector and want to use its connections in a workflow action widget? Go to [Design a UI for workflow actions](https://public-developer.central.internal.dynatrace.com/develop/guides/workflows/design-ui-for-workflow-actions.md#automationconnectionpicker).
