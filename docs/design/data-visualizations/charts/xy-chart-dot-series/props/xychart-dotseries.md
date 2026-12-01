## XYChart.DotSeries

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
