Use the `TextInput` component to request a small amount of information, such as a name or an email address. To let users input larger amounts of text, use a `TextArea` instead.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`TextInput`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `TextInput` |

**`ClearButton`**

| Attribute               | Value      |
| ----------------------- | ---------- |
| `data-dt-children-name` | `ClearAll` |
