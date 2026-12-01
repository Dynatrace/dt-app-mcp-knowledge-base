Use the `PageLayout` to structure app pages with persistent header, sidebar, content, and details panel slots, including responsive breakpoint handling and resizable panels.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`PageLayout`**

| Attribute           | Value        |
| ------------------- | ------------ |
| `data-dt-component` | `PageLayout` |

**`DetailsControlBar`**

| Attribute               | Value                                          |
| ----------------------- | ---------------------------------------------- |
| `data-dt-children-name` | `SwitchDetailsLayout`                          |
| `data-dt-properties`    | `` `state:${isSplit ? 'overlay' : 'split'}` `` |
| `data-dt-children-name` | `CloseX`                                       |

**`DetailsRegion`**

| Attribute           | Value        |
| ------------------- | ------------ |
| `data-dt-component` | `PageLayout` |

**`ResizeSeparator`**

| Attribute      | Value    |
| -------------- | -------- |
| `data-dt-name` | `Resize` |

**`SidebarRegion`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-children-name` | `ExpandCollapse` |
| `data-dt-properties`    | `state:collapse` |
| `data-dt-component`     | `PageLayout`     |
| `data-dt-children-name` | `CloseX`         |

**`SidebarHint`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-children-name` | `ExpandCollapse` |
| `data-dt-properties`    | `state:expand`   |
