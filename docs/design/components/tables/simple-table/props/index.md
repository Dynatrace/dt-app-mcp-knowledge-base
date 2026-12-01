Use `SimpleTable` to display small sets of data and Markdown. It doesn't support sorting, resizing, filtering, or virtualization. It behaves like a native HTML table.

**`SimpleTableProps`**

```ts
export declare type SimpleTableProps<TData = unknown> = SimpleTableBaseProps<TData> & StylingProps & DataTestId & MaskingProps & BehaviorTrackingProps;
```

**`SimpleTableBaseProps`**

| Prop                 | Type                                                                                                                                                                                                           | Default | Description                                                                                                   |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| `data` (required)    | `TData[]`                                                                                                                                                                                                      |         | Data given to the SimpleTable. Needs to be memoized in order to ensure performant update cycles.              |
| `columns` (required) | `SimpleTableColumnDef<TData>[]`                                                                                                                                                                                |         | Column definition given to the SimpleTable. Needs to be memoized in order to ensure performant update cycles. |
| `variant`            | `{ rowSeparation?: 'none' \| 'horizontalDividers' \| 'zebraStripes'; verticalDividers?: boolean; contained?: boolean; rowDensity?: 'default' \| 'condensed' \| 'comfortable'; fontStyle?: 'text' \| 'code'; }` |         | Configures the variant on the data table, impacting the visual representation.                                |
