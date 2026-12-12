## Actions

`DataTable` supports actions at **table**, **column**, **row**, **selected row(s)**, and **cell level**. Place each action at the level that matches what it affects.

For an accessible and consistent user experience, it's important to use the slots and built-in actions that `DataTable` provides for mouse, touch, and keyboard interactions. Overriding or moving the built-in actions, or replacing them with alternatives, breaks this consistency. Treat this guidance as the minimum and add more built-in `DataTable` features, if your use case requires.

### Table actions

- Use table actions for operations that affect the entire dataset, such as filtering or exporting.
- Add custom actions, such as a search, to the `DataTable.TableActions` slot.
- For data-heavy tables, provide line wrap (`DataTable.LineWrap`), column settings, and data download (`DataTable.DownloadData`). Line wrap applies only to tables with text content that can exceed the available space. Skip column settings and data download for non-interactive tables that contain only a limited amount of sample data.
- Provide column settings with `DataTable.ColumnOrderSettings` and `DataTable.VisibilitySettings` so users can reorder and show or hide columns. To let users pin columns, also add `DataTable.ColumnPinningSettings`.
- For structured lists, let users search or filter the dataset by adding a search or filter to the `DataTable.TableActions` slot.

![A DataTable with table-level actions above it: a button to add a cluster, "Refresh", and "Open with".](https://developer.dynatrace.com/assets/images/datatable-table-actions-light-d5c2ae80e9bb650148396f432de3a3e7.webp)

### Column actions

- Use column actions for operations that affect a specific column, such as sorting or column visibility.
- Users open column actions from the menu button in the column header or by right-clicking the header.
- Provide column sorting and column resizing.
  - Skip sorting when functionality or processing logic determines the row order, when you enable [rowOrdering](https://developer.dynatrace.com/design/components/tables/DataTable.md#configure-row-order), when sorting would lead to unclear results, or for non-interactive tables that contain only a limited amount of sample data.
  - Skip resizing for tables with only one content column.
- For data-heavy tables, also provide column reordering, column line wrap, and column visibility. Column line wrap applies only to columns with text content that can exceed the available space. Skip reordering and visibility for non-interactive tables that contain only a limited amount of sample data.
- Add custom actions to the `DataTable.ColumnActions` slot. Order the items in the slot as follows:
  1. Custom actions defined with `TableActionsMenu.Item`
  2. `TableActionsMenu.ColumnOrder`
  3. `TableActionsMenu.LineWrap`
  4. `TableActionsMenu.HideColumn`

![A DataTable with column actions: a menu on the Cluster column offering "Enable line wrap" and "Hide column".](https://developer.dynatrace.com/assets/images/datatable-column-actions-light-7274981e02add10f3c7ff6a9eef2dcc6.webp)

![Two data-heavy DataTables showing column actions: a menu on the "Namespace" column with custom actions "Summarize" and "Extract fields" above the built-in "Move left", "Move right", "Enable line wrap", and "Hide column", and the "Namespace" column being dragged to reorder it.](https://developer.dynatrace.com/assets/images/datatable-column-actions-data-heavy-light-c7927aaa8244a2d82c575af94b8af31b.webp)

### Row actions

- Use row actions for operations related to specific rows, such as "Edit" or "View details".
- Add row actions to the `DataTable.RowActions` slot.
- Use interactive elements, such as `Button`, `Select`, or `Switch`, for actions that users need to access at all times.
- Use a `Menu` for actions or navigation items that users don't need to access at all times.

![A DataTable with row actions: an "Edit" button at the end of each row.](https://developer.dynatrace.com/assets/images/datatable-row-actions-light-deeada8f52a46f720198fb0c04b190aa.webp)

### Selected row actions

- Use selected row actions for operations that users can perform on one or multiple selectable rows simultaneously.
- Add selected row actions to the `DataTable.SelectedRowsActions` slot. They appear above the table header only when at least one row is selected.

![A DataTable with selected row actions: two rows checked, showing a toolbar with "Edit config" and "Open with".](https://developer.dynatrace.com/assets/images/datatable-selected-row-actions-light-867d299fef0c1106da0e0dd8e675a16d.webp)

### Cell actions

- Use cell actions for operations related to specific cells, such as "Copy to clipboard" or other context-specific activities for a particular piece of data.
- Add cell actions to the `DataTable.CellActions` slot. Users open cell actions from the cell's menu button or by right-clicking the cell.
- For data-heavy tables, let users copy the content of every cell with `TableActionsMenu.CopyItem`. Make it the first item in the cell actions. All other cell actions are optional.
- To make certain row actions easier to reach, you can also add them to the cell actions menu.
  - Label what the action affects. For example, label the row action "Disable" as "Disable alert" in the cell actions menu of an alerts list, so users understand that it affects the whole row, not just the cell.
  - Add row actions only to the cell actions of columns where they make sense. For example, add "Open details" to the name column of a cluster list, but not to the CPU usage column.

![A DataTable with cell actions: a menu on a CPU cell offering "Copy value".](https://developer.dynatrace.com/assets/images/datatable-cell-actions-light-ea4c3f70af47f7b34026c02948818f03.webp)
