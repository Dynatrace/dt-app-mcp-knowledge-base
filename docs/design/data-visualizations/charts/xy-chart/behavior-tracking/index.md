The `XYChart` encompasses various types of charts that utilize both x-axis and y-axis for data representation, designed to visually display and analyze data that involve two numerical variables.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`XYChart`**

| Attribute           | Value     |
| ------------------- | --------- |
| `data-dt-component` | `XYChart` |

**`ChartToolbarRenderer`**

| Attribute            | Value                             |
| -------------------- | --------------------------------- |
| `data-dt-name`       | `ToolbarExpand`                   |
| `data-dt-name`       | `ToolbarTools`                    |
| `data-dt-properties` | `state:changeMode`, `state:tools` |

**`DownloadDataButton`**

| Attribute      | Value                 |
| -------------- | --------------------- |
| `data-dt-name` | `ToolbarDownloadData` |

**`ExploreButton`**

| Attribute      | Value                |
| -------------- | -------------------- |
| `data-dt-name` | `ToolbarExploreMode` |

**`PanButton`**

| Attribute      | Value            |
| -------------- | ---------------- |
| `data-dt-name` | `ToolbarPanMode` |

**`ResetButton`**

| Attribute      | Value          |
| -------------- | -------------- |
| `data-dt-name` | `ToolbarReset` |

**`ZoomInOutButtons`**

| Attribute      | Value            |
| -------------- | ---------------- |
| `data-dt-name` | `ToolbarZoomIn`  |
| `data-dt-name` | `ToolbarZoomOut` |

**`ZoomModeButton`**

| Attribute      | Value             |
| -------------- | ----------------- |
| `data-dt-name` | `ToolbarZoomMode` |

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
