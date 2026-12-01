The `DonutChart` is a variation of a pie chart with a circular shape and a hole in the center. It divides the total amount into proportional slices, each representing a category or value. The key difference is the presence of the central hole, which allows placing additional information in the available space.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`DonutChart`**

| Attribute           | Value        |
| ------------------- | ------------ |
| `data-dt-component` | `DonutChart` |

**`PieChartPlot`**

| Attribute           | Value  |
| ------------------- | ------ |
| `data-dt-chart-svg` | `true` |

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
