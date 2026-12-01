The `HoneycombChart` displays data in a grid of tiles (shaped as hexagons, squares, or circles), one tile per datapoint.

Provide `data` in the unified `ChartData` format — a flat array of objects. The tile value is resolved through the `valueAccessor` prop, which defaults to `"value"` and supports dot-notation for nested fields (e.g. `"metrics.responseTime"`). Values can be numeric (numerical hive) or string (categorical hive). Coloring is controlled with the `colorPalette` prop.

**See also**

- HoneycombChartAccessorDataProps

A honeycomb chart organizes and presents data in a visually structured way, making it easier for viewers to analyze and interpret information.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`HoneycombChart`**

| Attribute           | Value            |
| ------------------- | ---------------- |
| `data-dt-component` | `HoneycombChart` |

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
