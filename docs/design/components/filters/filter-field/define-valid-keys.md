## Define valid keys

You can define a list of keys in the `validatorMap` property to be interpreted as valid. For any keys that aren't in the list, `FilterField` will show an error. By setting the `exhaustive` property of `validatorMap` to `false`, users can enter any key without triggering an error.

**ValidatorMapKeyPredicates**

```tsx
import { useEffect, useRef, useState } from 'react';

import {
  FilterField,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  Switch,
  type FormControlWithOverlayRef,
} from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';

const defaultValue =
  'Cluster = k8s-cluster-loadtest Namespace = local-dev-namespace-3 Duration < 100s ';

const ValidatorMapKeyPredicates = () => {
  const [exhaustive, setExhaustive] = useState<boolean>(true);
  const filterFieldRef = useRef<FormControlWithOverlayRef>(null);

  const validatorMap: FilterFieldValidatorMap = {
    // highlight-start
    keyPredicates: ['Cluster', 'Namespace'],
    exhaustive: exhaustive,
    // highlight-end
  };

  useEffect(() => {
    filterFieldRef.current?.validate();
  }, []);

  return (
    <Flex flexDirection="column">
      <FormField style={{ flexGrow: '1' }}>
        <FilterField
          aria-label="Filter data"
          ref={filterFieldRef}
          defaultValue={defaultValue}
          validatorMap={validatorMap}
          autoSuggestions
        />
      </FormField>
      <Switch value={exhaustive} onChange={setExhaustive}>
        Exhaustive
      </Switch>
    </Flex>
  );
};
```

### Resolve keys asynchronously

If the set of keys isn't known up front, for example because it depends on a backend schema, provide a `resolveKey` function on the `validatorMap`. `FilterField` calls it with the key and an `AbortSignal` once the user commits a key that isn't declared in `keyPredicates`. Return the key configuration, such as `valueType`, `comparisonOperators`, `valuePredicate`, or `validateValue`, or a `Promise` of it. The configuration applies as if you had declared the key in `keyPredicates`. Return `undefined` if the key doesn't exist.

The `resolveKey` function doesn't add key suggestions. Return them from `onSuggest`, as shown in [Load suggestions asynchronously](#load-suggestions-asynchronously).

**ResolveKey**

```tsx
import { useCallback, useMemo, useState } from 'react';

import {
  FilterField,
  type FilterFieldKeySuggestionConfig,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';

const keys = [
  { value: 'status' },
  { value: 'latency' },
  { value: 'unknown-key' },
];

const keyConfigs: Record<
  string,
  Omit<FilterFieldKeySuggestionConfig, 'key'>
> = {
  status: { valuePredicate: ['ok', 'degraded', 'failed'] },
  latency: {
    valueType: 'Number',
    comparisonOperators: ['equals', 'greater-than', 'less-than'],
  },
};

/**
 * Shows how to resolve the configuration of a key asynchronously with `resolveKey`.
 */
const ResolveKey = () => {
  const [value, setValue] = useState('');

  // highlight-start
  const resolveKey = useCallback<
    NonNullable<FilterFieldValidatorMap['resolveKey']>
  >(
    (key, signal) =>
      new Promise((resolve, reject) => {
        const timer = setTimeout(() => resolve(keyConfigs[key]), 800);
        signal.addEventListener('abort', () => {
          clearTimeout(timer);
          reject(new Error('aborted'));
        });
      }),
    [],
  );

  const validatorMap = useMemo<FilterFieldValidatorMap>(
    () => ({ resolveKey }),
    [resolveKey],
  );
  // highlight-end

  return (
    <FormField>
      <FilterField
        aria-label="Filter data"
        value={value}
        onChange={setValue}
        validatorMap={validatorMap}
        onSuggest={(state) =>
          state?.suggestionTypes.includes('key')
            ? { key: { suggestions: keys } }
            : undefined
        }
        autoSuggestions
      />
      <FormFieldMessages />
    </FormField>
  );
};
```

The `resolveKey` behaves as follows:

- **Memoize `resolveKey`.** `FilterField` clears its cache and aborts running calls whenever the function identity changes, for example when you define it inline. An unstable `resolveKey` refetches on every render and can cause a render loop if the parent re-renders on `onValidityChange`. To force a refresh, for example after a permission change, pass a new function on purpose.
- **A cached configuration is never refetched.** A consumer-side time to live (TTL), such as the `staleTime` of React Query, has no effect. Only a new function identity refreshes the configuration.
- **Return `undefined` for words that aren't keys.** `FilterField` also requests single words and quoted phrases that users enter as free text, and caches `undefined` like any other result. With `exhaustive: true` (default), such a key is invalid once the call settled. With `exhaustive: false`, it's valid. While the call is pending, the key isn't flagged. `exhaustive` is ignored when you provide `validateStatement`.
- **The key is trimmed.** `resolveKey` receives the key without whitespace or wrapping quotes.
- **`onChange` isn't called when a key resolves.** The value doesn't change. Use `onValidityChange` or the `onFilter` payload to react to the resolved validity. See [Use FilterField in a form](#use-filterfield-in-a-form).
- **Forward the `signal`** to `fetch` or your data layer to cancel requests that are superseded due to a key being edited or removed.
