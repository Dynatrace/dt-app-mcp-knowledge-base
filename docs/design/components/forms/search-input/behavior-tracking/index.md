Use the `SearchInput` component for search queries. It includes a built-in `Clear` button for quick resets.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`SearchInput`**

| Attribute           | Value         |
| ------------------- | ------------- |
| `data-dt-component` | `SearchInput` |

**`ClearButton`**

| Attribute               | Value      |
| ----------------------- | ---------- |
| `data-dt-children-name` | `ClearAll` |

**`Stepper`**

| Attribute               | Value           |
| ----------------------- | --------------- |
| `data-dt-children-name` | `PreviousMatch` |
| `data-dt-children-name` | `NextMatch`     |
