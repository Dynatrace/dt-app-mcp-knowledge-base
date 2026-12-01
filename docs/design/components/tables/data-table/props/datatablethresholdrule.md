## DataTableThresholdRule

Threshold configuration that can be applied to highlight something matching the id.

**`DataTableThresholdRule`**

```ts
export declare type DataTableThresholdRule<TData extends DataTableRowData> = {
    comparator: 'greater-than' | 'less-than' | 'greater-than-or-equal-to' | 'less-than-or-equal-to' | 'equal-to' | 'not-equal-to';
    value: number;
    accessor?: string | ((row: TData) => number);
} | {
    comparator: 'equal-to' | 'not-equal-to';
    value: string;
    accessor?: string | ((row: TData) => string);
} | {
    comparator: (rowData: TData) => boolean;
};
```
