## Behavior tracking

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`FilterBar`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `FilterBar` |

**`MoreMenu`**

| Attribute               | Value                       |
| ----------------------- | --------------------------- |
| `data-dt-children-name` | `AddFilter`                 |
| `data-dt-ancestor`      | `` `#${filterBarRootId}` `` |
