The `CategoricalBarChart` visually displays the frequencies or values of distinct categories using rectangular bars. Each bar's length or height corresponds to the quantity or value associated with a specific category, making it easy to compare the relative differences among categories.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`CategoricalBarChart`**

| Attribute           | Value                 |
| ------------------- | --------------------- |
| `data-dt-component` | `CategoricalBarChart` |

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

**`ChartActionsMenu`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-children-name` | `TooltipSeriesItems` |

**`useDefaultAction`**

| Attribute               | Value             |
| ----------------------- | ----------------- |
| `data-dt-children-name` | `TooltipCopyName` |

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

**`CategoricalBarToXY`**

| Attribute           | Value                 |
| ------------------- | --------------------- |
| `data-dt-component` | `CategoricalBarChart` |
