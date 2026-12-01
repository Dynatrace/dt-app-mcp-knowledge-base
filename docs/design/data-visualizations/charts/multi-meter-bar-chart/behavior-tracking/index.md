The `MultiMeterBarChart` is a more complex version of the single meter bar, it allows for different data inputs to be considered when presenting progress toward a goal, consumption of a total, etc.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`MultiMeterBarChart`**

| Attribute           | Value                |
| ------------------- | -------------------- |
| `data-dt-component` | `MultiMeterBarChart` |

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
