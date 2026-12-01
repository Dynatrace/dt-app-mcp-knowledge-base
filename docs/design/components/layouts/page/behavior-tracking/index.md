:::caution Deprecated

The `Page` component is deprecated and will be removed in a future release. Please use `PageLayout` instead.

:::

The `Page` component provides the basic layout for your app with slots for a header, sidebar, main content, and a detail view. The `Main` slot is the only slot that is mandatory for rendering the `Page`; every other slot is optional.

Check out the [UI and design guidelines](https://public-developer.central.internal.dynatrace.com/design/patterns/app-structure.md#page) for more information on how to structure your app using the page.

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
