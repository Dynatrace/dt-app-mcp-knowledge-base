NotificationSettings component

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`NotificationSettings`**

| Attribute           | Value                  |
| ------------------- | ---------------------- |
| `data-dt-component` | `NotificationSettings` |

**`ToggleButton`**

| Attribute               | Value                                   |
| ----------------------- | --------------------------------------- |
| `data-dt-children-name` | `ToggleNotifications`                   |
| `data-dt-properties`    | `` `state:${enabled ? 'off' : 'on'}` `` |
