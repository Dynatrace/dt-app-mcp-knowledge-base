The `TreeMap` visualizes the distribution of hierarchical data. It uses nested rectangles of different sizes and colors to show how much each category or subcategory contributes to the whole data set.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`TreeMap`**

| Attribute           | Value     |
| ------------------- | --------- |
| `data-dt-component` | `TreeMap` |

**`ChartToolbarRenderer`**

| Attribute            | Value                             |
| -------------------- | --------------------------------- |
| `data-dt-name`       | `ToolbarExpand`                   |
| `data-dt-name`       | `ToolbarTools`                    |
| `data-dt-properties` | `state:changeMode`, `state:tools` |

**`CollapseButton`**

| Attribute      | Value             |
| -------------- | ----------------- |
| `data-dt-name` | `ToolbarCollapse` |

**`useLegendItemActions`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-children-name` | `LegendCopyName` |

**`ChartLegendIcon`**

| Attribute               | Value                      |
| ----------------------- | -------------------------- |
| `data-dt-children-name` | `LegendHideItem`           |
| `data-dt-properties`    | `state:hide`, `state:show` |

**`ChartLegendItemLabel`**

| Attribute               | Value               |
| ----------------------- | ------------------- |
| `data-dt-children-name` | `LegendIsolateItem` |

**`ChartLegendSeriesActions`**

| Attribute               | Value               |
| ----------------------- | ------------------- |
| `data-dt-children-name` | `LegendSeriesItems` |
