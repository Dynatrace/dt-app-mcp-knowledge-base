## Search

- If your app uses a `FilterField`, implement the search in the `FilterField`.
- If the `FilterField` search doesn't cover the dataset, add a Strato `SearchInput` to the dataset. See [SearchInput usage](https://developer.dynatrace.com/design/components/forms/SearchInput/usage.md).
- If your app has multiple data tables that cover different datasets, you can add a `SearchInput` to each table.
