## XYChart.BarSeries

`XYChart.BarSeries` provides a slot for defining a `BarSeries`.

**`XYChartBarSeriesProps`**

```ts
export declare type XYChartBarSeriesProps = (BarSeriesProps<typeof BAR_VARIANT_SINGLE> | BarSeriesProps<typeof BAR_VARIANT_GROUP> | BarSeriesProps<typeof BAR_VARIANT_STACK>) & {
    actions?: (datapoint: XYChartBarSeriesActionItem, series?: XYChartBarSeries) => SeriesActionsTemplate;
};
```
