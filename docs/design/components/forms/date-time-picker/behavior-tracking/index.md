Component to comfortably enter a date time value. The `DateTimePicker` component automatically uses the user's settings for the locale and timezone and formats the date and time accordingly.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`DateTimePicker`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-component`     | `DateTimePicker` |
| `data-dt-children-name` | `ClearAll`       |

**`DateSelector`**

| Attribute               | Value                                 |
| ----------------------- | ------------------------------------- |
| `data-dt-children-name` | `ShowCalendar`                        |
| `data-dt-ancestor`      | ``rootId ? `#${rootId}` : undefined`` |
