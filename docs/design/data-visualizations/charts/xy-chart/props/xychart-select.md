## XYChart.Select

`XYChart.Select` provides a slot that enables functionality for selecting a specific area in the chart.

**`XYChartSelectProps`**

| Prop       | Type                                                                                                                  | Default | Description                                                                                                          |
| ---------- | --------------------------------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------- |
| `disabled` | `boolean`                                                                                                             | `false` | When \`true\`, suppresses pointer-based drag-to-select gestures. No selection tooltip appears while the prop is set. |
| `actions`  | `(selectedSeries: XYChartSelectedSeries, selectionDomain: XYChartSelectedDomains) => ReactNode \| Promise<ReactNode>` |         | Custom actions handler                                                                                               |
