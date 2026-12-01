The `IntentButton` is a dedicated component for sending [intents](https://public-developer.central.internal.dynatrace.com/develop/guides/navigation/intents.md). The `IntentButton` only works within the AppShell context.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`IntentButton`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-component`     | `IntentButton`   |
| `data-dt-children-name` | `OpenIntentMenu` |
