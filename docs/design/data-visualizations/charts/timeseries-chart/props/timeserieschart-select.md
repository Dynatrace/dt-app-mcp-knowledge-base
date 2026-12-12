## TimeseriesChart.Select

`TimeseriesChart.Select` provides a slot that enables functionality for selecting a specific area in the chart.

**`TimeseriesSelectProps`**

| Prop      | Type                                                                                               | Default | Description            |
| --------- | -------------------------------------------------------------------------------------------------- | ------- | ---------------------- |
| `actions` | `(selectedSeries: Timeseries[], selectionDomain: [Date, Date]) => ReactNode \| Promise<ReactNode>` |         | Custom actions handler |
