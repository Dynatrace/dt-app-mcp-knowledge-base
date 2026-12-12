## When not to use

- Users need to enter general text data unrelated to search or filtering. Use [TextInput](https://developer.dynatrace.com/design/components/forms/TextInput.md) instead.
- Users need structured filtering with multiple criteria (facets, date ranges, categories). Use [FilterBar](https://developer.dynatrace.com/design/components/filters/FilterBar.md) instead.
- Users are technical and need advanced filtering features. Use [FilterField](https://developer.dynatrace.com/design/components/filters/FilterField.md) instead.
- The dataset is already covered by the search in a [FilterField](https://developer.dynatrace.com/design/components/filters/FilterField.md). Add a `SearchInput` only if its scope differs from that of the `FilterField` search, and scope each search clearly so their functionalities don't overlap.
