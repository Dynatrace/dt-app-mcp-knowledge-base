The `PasswordInput` component can be used to hide user input. Always use a `PasswordInput` when your app asks for sensitive data, such as a password. Users can click on the eye icon to hide or show their data.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`PasswordInput`**

| Attribute               | Value              |
| ----------------------- | ------------------ |
| `data-dt-component`     | `PasswordInput`    |
| `data-dt-children-name` | `ShowHidePassword` |

**`ClearButton`**

| Attribute               | Value      |
| ----------------------- | ---------- |
| `data-dt-children-name` | `ClearAll` |
