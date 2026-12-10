## Component overview

Choose the simplest filter component or combination that meets users' filtering needs.

### FilterField

An advanced filtering component that supports complex filtering with [Filter field syntax](https://docs.dynatrace.com/docs/shortlink/ui-filter-field) and auto-suggestions. Use it for large datasets with more than five filter categories and several operators, for power users who build queries, and for scenarios that require OR operations. See [FilterField usage](https://developer.dynatrace.com/design/components/filters/FilterField/usage.md).

> **Note**
>
> `DQLEditor` may be used instead of `FilterField` in special cases where users need to combine advanced filtering with editing DQL queries.

### FilterBar

A versatile filtering component that supports text input, single or multiple selection, booleans, and more, based on form components. Use it for tables or lists with five or fewer filter categories, when users need a few visible, simple filters at the same time and no query-building skills. `TimeframeSelector` provides the time filtering. See [FilterBar usage](https://developer.dynatrace.com/design/components/filters/FilterBar/usage.md).

### SegmentSelector

A component for filtering data by predefined [Segments](https://docs.dynatrace.com/docs/shortlink/segments), such as applications, infrastructure, or organizational units. It works as a top-level filter that sets the scope for additional filters. See [SegmentSelector usage](https://developer.dynatrace.com/design/components/filters/SegmentSelector/usage.md).

### TimeframeSelector

A component for filtering data by timeframe, for scoping data by time and analyzing historical data. It also provides the time filtering in `FilterBar`. See [TimeframeSelector usage](https://developer.dynatrace.com/design/components/filters/TimeframeSelector/usage.md).

### Form components

Form components provide the filter logic for `FilterBar` and can also be used as standalone filters:

- Single selection - `Radio`, `Checkbox`, or `Select`
- Multiple selection - `Checkbox` or `Select`
- Boolean - `Switch`
- Date/time picker - `DateTimePicker`
- Text - `TextInput`

Use form components for the filter logic in `FilterBar`, for standalone filters on simple datasets or lists, and for [filters in the sidebar](#note-about-filters-in-the-sidebar) in combination with `FilterField`.
