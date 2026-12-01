Use the `AppHeader` to provide a persistent responsive header with app navigation, home button, and global action items available throughout your app.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`ActionItems`**

| Attribute               | Value             |
| ----------------------- | ----------------- |
| `data-dt-component`     | `AppHeader`       |
| `data-dt-children-name` | `OpenMoreActions` |

**`AppHeader`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `AppHeader` |

**`Navigation`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-component`     | `AppHeader`          |
| `data-dt-children-name` | `OpenNavigationMenu` |
