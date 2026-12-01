The `XYChart` encompasses various types of charts that utilize both x-axis and y-axis for data representation, designed to visually display and analyze data that involve two numerical variables.

**`XYChartProps`**

| Prop              | Type                  | Default    | Description                                                                                                    |
| ----------------- | --------------------- | ---------- | -------------------------------------------------------------------------------------------------------------- |
| `data` (required) | `XYChartData[]`       |            | Data object for the xy chart.                                                                                  |
| `height`          | `number \| string`    | `300px`    | Chart height. When a number is specified, it's treated as pixels, otherwise a valid height string is expected. |
| `width`           | `number \| string`    | `100%`     | Chart width. When a number is specified, it's treated as pixels, otherwise a valid width string is expected.   |
| `colorPalette`    | `XYChartColorPalette` | `'blue'`   | Color palette for the xy chart.                                                                                |
| `loading`         | `boolean`             | `false`    | Show the loading indicator when truthy.                                                                        |
| `truncationMode`  | `TruncationMode`      | `'middle'` | Truncation mode to be used as start, middle or end, and applied to all the parts that truncate text.           |

### XYChart.XAxis

To configure the x-axis, add `XYChart.XAxis` to the xy chart.

**`XYChartXAxisProps`**

```ts
export declare type XYChartXAxisProps = XYChartAxisProps & {
    tickLabelLayout?: TickLabelLayout;
    position: XYChartXAxisPosition;
    disableZoom?: boolean;
    disablePan?: boolean;
    initialZoom?: [Date, Date] | [number, number];
    currentZoom?: [Date, Date] | [number, number];
    infiniteZoom?: boolean;
    onZoomChange?: ZoomChangeHandler;
};
```

### XYChart.YAxis

To configure the y-axis, add `XYChart.YAxis` to the xy chart.

**`XYChartYAxisProps`**

```ts
export declare type XYChartYAxisProps = XYChartAxisProps & {
    position: XYChartYAxisPosition;
};
```

### XYChart.Legend

To configure the legend, add `XYChart.Legend` to the xy chart.

**`XYChartChartLegendProps`**

```ts
export declare type XYChartChartLegendProps = LegendProps;
```

### XYChart.Toolbar

To customise the toolbar, add `XYChart.Toolbar` to the xy chart.

**`XYChartToolbarProps`**

```ts
export declare type XYChartToolbarProps = Omit<ChartToolbarConfig, 'downloadData'> & {
    hidden?: boolean;
};
```

### XYChart.EmptyState

`XYChart.EmptyState` provides a slot where the Empty state wrapper can be set.

**`EmptyStateProp`**

| Prop                  | Type        | Default | Description |
| --------------------- | ----------- | ------- | ----------- |
| `children` (required) | `ReactNode` |         |             |

### XYChart.ErrorState

`XYChart.ErrorState` provides a slot where the Error state wrapper can be set.

**`ErrorStateProps`**

| Prop                  | Type                                                   | Default | Description |
| --------------------- | ------------------------------------------------------ | ------- | ----------- |
| `children` (required) | `ReactNode \| ((errorMessage: string) => JSX.Element)` |         |             |

### XYChart.RectSeries

`XYChart.RectSeries` provides a slot for defining a `RectSeries`.

**`XYChartRectSeriesProps`**

| Prop                       | Type                                                                                            | Default | Description                                                                                                                                                                                                                                             |
| -------------------------- | ----------------------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `x1Accessor`               | `string`                                                                                        |         | Accessor function to retrieve the data for the x1.                                                                                                                                                                                                      |
| `y1Accessor`               | `string`                                                                                        |         | Accessor function to retrieve the data for the y1.                                                                                                                                                                                                      |
| `valueAccessor` (required) | `string`                                                                                        |         | Accessor function to retrieve the data for the value.                                                                                                                                                                                                   |
| `valueAccessorLabel`       | `string`                                                                                        |         | A custom label to overwrite the valueAccessor when naming the value                                                                                                                                                                                     |
| `valueMin`                 | `number`                                                                                        |         | If specified, all values coming from the valueAccessor that are under this number will display a default color. Doesn't apply for category values.                                                                                                      |
| `valueMax`                 | `number`                                                                                        |         | If specified, all values coming from the valueAccessor that are above this number will display a default color. Doesn't apply for category values.                                                                                                      |
| `valueFormatter`           | `Formatter \| FormatOptions<Unit, ConvertibleUnit>`                                             |         | If specified, the value coming from the valueAccessor will be formatted with given formatter options. Doesn't apply for string values.                                                                                                                  |
| `valueUnit`                | `ChartUnit`                                                                                     |         | A custom unit to be displayed in the Legend for number values                                                                                                                                                                                           |
| `actions`                  | `(datapoint: XYChartRectSeriesActionItem, series?: XYChartRectSeries) => SeriesActionsTemplate` |         | Custom actions to be shown in the tooltip and legend. For tooltip, information about the selected datapoint is displayed. For legend, the first parameter returns the first datapoint of the series and the second parameter returns the series object. |

### XYChart.DotSeries

`XYChart.DotSeries` provides a slot for defining a `DotSeries`.

**`XYChartDotSeriesProps`**

```ts
export declare type XYChartDotSeriesProps = XYChartSeriesBaseProps & ShapeColorSelectionProp & {
    name?: string;
    x1Accessor?: string;
    y1Accessor?: string;
    seriesIdAccessor?: string;
    nameAccessor?: string;
    actions?: (datapoint: XYChartDotSeriesActionItem, series?: XYChartDotSeries) => SeriesActionsTemplate;
    shape?: PointShapeType;
};
```

### XYChart.LineSeries

`XYChart.LineSeries` provides a slot for defining a `LineSeries`.

**`XYChartLineSeriesProps`**

```ts
export declare type XYChartLineSeriesProps = Omit<XYChartSeriesBaseProps, 'colorPalette'> & ShapeColorSelectionProp & {
    x1Accessor?: string;
    y1Accessor?: string;
    seriesIdAccessor: string;
    nameAccessor: string;
    actions?: (datapoint: XYChartLineSeriesActionItem, series?: XYChartLineSeries) => SeriesActionsTemplate;
    pointsDisplay?: PointsDisplay;
    curve?: XYChartSeriesCurve;
};
```
