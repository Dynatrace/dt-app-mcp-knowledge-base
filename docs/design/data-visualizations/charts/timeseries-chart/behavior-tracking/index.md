The `TimeseriesChart` visually represents data in sequential order of time. It's used to observe trends, patterns, and fluctuations in the data over a specific time period.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`TimeseriesChart`**

| Attribute           | Value             |
| ------------------- | ----------------- |
| `data-dt-component` | `TimeseriesChart` |

**`ChartToolbarRenderer`**

| Attribute            | Value                             |
| -------------------- | --------------------------------- |
| `data-dt-name`       | `ToolbarExpand`                   |
| `data-dt-name`       | `ToolbarTools`                    |
| `data-dt-properties` | `state:changeMode`, `state:tools` |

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

**`TimeseriesToXY`**

| Attribute           | Value             |
| ------------------- | ----------------- |
| `data-dt-component` | `TimeseriesChart` |
