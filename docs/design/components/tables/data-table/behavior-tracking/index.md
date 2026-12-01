Use `DataTable` to display and manage datasets with rich interactions such as sorting, filtering, pagination, and row selection.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`DataTable`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |

**`PaginationInternal`**

| Attribute               | Value                    |
| ----------------------- | ------------------------ |
| `data-dt-children-name` | `PaginationPageIndex`    |
| `data-dt-children-name` | `PaginationPreviousPage` |
| `data-dt-children-name` | `PaginationNextPage`     |
| `data-dt-children-name` | `PaginationPageSize`     |

**`SubRowExpanders`**

| Attribute               | Value                                                      |
| ----------------------- | ---------------------------------------------------------- |
| `data-dt-children-name` | `SubRowExpandCollapseAll`                                  |
| `data-dt-properties`    | `` `state:${isAllRowsExpanded ? 'collapse' : 'expand'}` `` |
| `data-dt-children-name` | `SubRowExpandCollapse`                                     |
| `data-dt-properties`    | `` `state:${isExpanded ? 'collapse' : 'expand'}` ``        |

**`DataTableAllColumnsHiddenEmptyState`**

| Attribute               | Value                                   |
| ----------------------- | --------------------------------------- |
| `data-dt-children-name` | `ColumnSettingsListHiddenColumnsAction` |

**`DataTableVisibilityFilterControls`**

| Attribute               | Value                             |
| ----------------------- | --------------------------------- |
| `data-dt-children-name` | `ColumnSettingsFilter`            |
| `data-dt-children-name` | `ColumnSettingsShowAll`           |
| `data-dt-children-name` | `ColumnSettingsHideAll`           |
| `data-dt-children-name` | `ColumnSettingsListHiddenColumns` |

**`LineWrapToolbarAction`**

| Attribute               | Value             |
| ----------------------- | ----------------- |
| `data-dt-children-name` | `ToolbarLineWrap` |

**`DataTableColumnSettings`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-children-name` | `OpenColumnSettings` |

**`DataTableNoFilterResultsEmptyState`**

| Attribute               | Value                       |
| ----------------------- | --------------------------- |
| `data-dt-children-name` | `ColumnSettingsClearSearch` |

**`DataTableHeaderCell`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-children-name` | `ColumnHeaderResize` |

**`ColumnOrderDragHandle`**

| Attribute               | Value                       |
| ----------------------- | --------------------------- |
| `data-dt-children-name` | `ColumnSettingsDragAndDrop` |

**`ColumnVisibilityToggle`**

| Attribute               | Value                          |
| ----------------------- | ------------------------------ |
| `data-dt-children-name` | `ColumnSettingsShowHideColumn` |

**`DataTableCell`**

| Attribute               | Value             |
| ----------------------- | ----------------- |
| `data-dt-children-name` | `OpenCellActions` |

**`SortingArrowIndicators`**

| Attribute               | Value                  |
| ----------------------- | ---------------------- |
| `data-dt-children-name` | `ColumnHeaderSortIcon` |
| `data-dt-properties`    | `state:clearSort`      |

**`ChipDeleteButton`**

| Attribute               | Value    |
| ----------------------- | -------- |
| `data-dt-children-name` | `Delete` |

**`RowActionsColumnDef`**

| Attribute               | Value            |
| ----------------------- | ---------------- |
| `data-dt-children-name` | `OpenRowActions` |

**`ChartActionsMenu`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-children-name` | `TooltipSeriesItems` |

**`DataTableSettingsModal`**

| Attribute               | Value                  |
| ----------------------- | ---------------------- |
| `data-dt-children-name` | `ColumnSettingsReset`  |
| `data-dt-children-name` | `ColumnSettingsCancel` |
| `data-dt-children-name` | `ColumnSettingsApply`  |
| `data-dt-component`     | `DataTable`            |

**`ColumnOrderSettingsDragAndDrop`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |

**`ColumnPinningMenu`**

| Attribute               | Value                              |
| ----------------------- | ---------------------------------- |
| `data-dt-children-name` | `OpenColumnSettingsPinningActions` |
| `data-dt-component`     | `DataTable`                        |
| `data-dt-children-name` | `ColumnSettingsPinLeft`            |
| `data-dt-children-name` | `ColumnSettingsPinRight`           |
| `data-dt-children-name` | `ColumnSettingsUnpin`              |

**`DataTableToolbarMenu`**

| Attribute               | Value             |
| ----------------------- | ----------------- |
| `data-dt-children-name` | `OpenToolbarMenu` |
| `data-dt-component`     | `DataTable`       |

**`DataTableDownloadData`**

| Attribute               | Value                     |
| ----------------------- | ------------------------- |
| `data-dt-children-name` | `ToolbarDownloadAll`      |
| `data-dt-children-name` | `ToolbarDownloadPage`     |
| `data-dt-children-name` | `ToolbarDownloadSelected` |

**`ColumnOrderDragAndDropContext`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |

**`RowOrderingDragAndDropContext`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |

**`FloatingMenu`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |

**`InlineUserActionsMenu`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DataTable` |
