Use the `SecretInput` to let users enter write-only secrets, such as API tokens. After a secret is stored, the input shows a fixed mask with a "Replace" button, so the secret can be changed but never displayed again.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`SecretInput`**

| Attribute           | Value         |
| ------------------- | ------------- |
| `data-dt-component` | `SecretInput` |
