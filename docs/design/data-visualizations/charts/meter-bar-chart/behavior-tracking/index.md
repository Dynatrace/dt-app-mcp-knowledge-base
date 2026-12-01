The `MeterBarChart` provides a lightweight and simple visualization progress toward a completion, consumption of a total, etc. It consists of a horizontal bar that gradually fills up with color or shading as it approaches the max value.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`SingleMeterBarChart`**

| Attribute           | Value                 |
| ------------------- | --------------------- |
| `data-dt-component` | `SingleMeterBarChart` |

**`MeterBarPlot`**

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
