## Enable nested keys

Nested keys let users filter on fields inside container keys. To enable them, set `nestedKeysConversion: true` in the `parserConfig` prop and declare each container key in the `validatorMap` with one of these value types:

| `valueType` | Notation                                                      | Example                                                     |
| ----------- | ------------------------------------------------------------- | ----------------------------------------------------------- |
| `'Record'`  | Subkeys in brackets                                           | `dt.metadata[operator_version] = "1.2.3"`                   |
| `'Tag'`     | Subkeys after a dot, for tags, labels, and request attributes | `aws.tags.env = prod`                                       |
| `'Array'`   | Contains, or an index in brackets                             | `process.technology = Java`, `process.technology[0] = Java` |

List the known subkeys in `subkeys`, either as strings or as key configs with their own `valueType`, `comparisonOperators`, `valuePredicate`, or nested `subkeys`. Set `exhaustive: false` to also accept subkeys that aren't listed. For arrays, set `elementType` to the type of the elements. `FilterField` validates and suggests subkeys like top-level keys.

**NestedKeys**

```tsx
import {
  FilterField,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';

const validatorMap: FilterFieldValidatorMap = {
  keyPredicates: [
    {
      key: 'dt.metadata',
      // highlight-next-line
      valueType: 'Record',
      subkeys: [
        { key: 'operator_version', valueType: 'String' },
        { key: 'replicas', valueType: 'Number' },
        {
          key: 'config',
          valueType: 'Record',
          subkeys: [
            {
              key: 'region',
              valueType: 'String',
              valuePredicate: ['emea', 'us-east', 'apac'],
            },
          ],
        },
      ],
    },
    {
      key: 'aws.tags',
      // highlight-next-line
      valueType: 'Tag',
      exhaustive: false,
      subkeys: [
        {
          key: 'env',
          valueType: 'String',
          valuePredicate: ['prod', 'staging', 'dev'],
        },
        { key: 'cost center', valueType: 'String' },
      ],
    },
    {
      key: 'k8s.namespace.label',
      valueType: 'Tag',
      subkeys: ['app.kubernetes.io/name', 'team'],
    },
    {
      key: 'process.technology',
      // highlight-next-line
      valueType: 'Array',
      elementType: 'String',
      valuePredicate: ['Java', 'Node.js', 'Python', 'Go'],
    },
    {
      key: 'events',
      valueType: 'Array',
      elementType: 'Record',
      subkeys: [
        { key: 'type', valueType: 'String' },
        { key: 'count', valueType: 'Number' },
      ],
    },
  ],
};

const parserConfig = { nestedKeysConversion: true };

const NestedKeys = () => {
  return (
    <FilterField
      aria-label="Filter data with nested keys"
      defaultValue="dt.metadata[config][region] = emea aws.tags.env = prod process.technology = Java"
      validatorMap={validatorMap}
      // highlight-next-line
      parserConfig={parserConfig}
      autoSuggestions
    />
  );
};
```

- Only keys declared as `'Tag'` are split at dots. Any other dot key stays a flat key.
- For an array of records, set `elementType: 'Record'` and list the fields of the elements in `subkeys`. `events[type] = error` matches if any element matches.
- Quote subkeys that contain special characters, for example `aws.tags."cost center"`.

In the syntax tree, a nested key is a `Subkey` node with the container key in `root` and one segment per subkey in `subkeys`: `SubkeyRecord`, `SubkeyTag`, or `SubkeyArray`.

> **Note**
>
> `nestedKeysConversion` will be enabled by default with the next major release. See [Upcoming changes](https://developer.dynatrace.com/changelogs/design-system/upcoming-changes.md) for details.
