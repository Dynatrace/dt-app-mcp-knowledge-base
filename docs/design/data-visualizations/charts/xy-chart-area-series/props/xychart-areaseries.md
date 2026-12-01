## XYChart.AreaSeries

`XYChart.AreaSeries` provides a slot for defining an `AreaSeries`.

**`XYChartAreaSeriesProps`**

```ts
export declare type XYChartAreaSeriesProps = Omit<XYChartSeriesBaseProps, 'colorPalette' | 'x0Accessor' | 'y0Accessor'> & ShapeColorSelectionProp & {
    x0Accessor?: string;
    y0Accessor?: string;
    x1Accessor?: string;
    y1Accessor?: string;
    seriesIdAccessor: string;
    nameAccessor: string;
    pointsDisplay?: PointsDisplay;
    curve?: XYChartSeriesCurve;
    actions?: (datapoint: XYChartAreaSeriesActionItem, series?: XYChartAreaSeries) => SeriesActionsTemplate;
};
```
