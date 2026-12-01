## XYChart.LineSeries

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
