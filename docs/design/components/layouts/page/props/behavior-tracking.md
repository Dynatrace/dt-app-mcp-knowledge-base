## Behavior tracking

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`DetailView`**

| Attribute           | Value  |
| ------------------- | ------ |
| `data-dt-component` | `Page` |

**`Panel`**

| Attribute      | Value    |
| -------------- | -------- |
| `data-dt-name` | `Resize` |

**`Page`**

| Attribute           | Value  |
| ------------------- | ------ |
| `data-dt-component` | `Page` |

**`PanelControlButton`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-children-name` | `ExpandCollapse` |

**`Sidebar`**

| Attribute               | Value                                              |
| ----------------------- | -------------------------------------------------- |
| `data-dt-component`     | `Page`                                             |
| `data-dt-children-name` | `CloseX`                                           |
| `data-dt-name`          | `ExpandCollapse`                                   |
| `data-dt-properties`    | `state:expand`                                     |
| `data-dt-children-name` | `ExpandCollapse`                                   |
| `data-dt-properties`    | `` `state:${dismissed ? 'expand' : 'collapse'}` `` |
