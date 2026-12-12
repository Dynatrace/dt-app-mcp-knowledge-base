## Provide custom suggestions

Return a grouped-suggestion config from the `onSuggest` callback to render your own suggestions alongside the auto / `validatorMap` suggestions. The returned value is a `FilterFieldGroupedSuggestions` record keyed by `key`, `value`, `comparisonOperator`, or a custom group name. Returning nothing adds no custom suggestions beyond those already cached for the token.

The `onSuggest` callback receives the current `state`, so you can decide what to return based on `suggestionTypes` and `currentTokens`. Groups that share a key with an auto group render under a single header with the auto suggestions first, followed by the custom suggestions.

**ConfigBasedSuggestions**

```tsx
import { useState } from 'react';

import {
  FilterField,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';
import { Flex } from '@dynatrace/strato-components/layouts';

const validatorMap: FilterFieldValidatorMap = {
  keyPredicates: [
    { key: 'host.name', valueType: 'String' },
    { key: 'service.name', valueType: 'String' },
  ],
};

const recommendedKeys = [
  { value: 'k8s.namespace.name', displayValue: 'Namespace' },
  { value: 'k8s.pod.name', displayValue: 'Pod' },
];

const ConfigBasedSuggestions = () => {
  const [value, setValue] = useState('');

  return (
    <Flex flexDirection="column">
      <FilterField
        aria-label="Filter data"
        autoSuggestions
        validatorMap={validatorMap}
        onChange={(nextValue) => setValue(nextValue)}
        // highlight-start
        onSuggest={(state) =>
          state?.suggestionTypes.includes('key')
            ? {
                Recommended: {
                  label: 'Recommended',
                  suggestions: recommendedKeys,
                },
              }
            : undefined
        }
        // highlight-end
      />
      <code>{value}</code>
    </Flex>
  );
};
```
