## Load suggestions asynchronously

To load suggestions async, return a `Promise` from `onSuggest`. The suggestions overlay displays a loading state while the request is pending.

**AsyncSuggestions**

```tsx
import { useCallback, useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import {
  FilterField,
  FilterFieldSuggestionsCallback,
  type FilterFieldValueNode,
  isFilterFieldListNode,
  type FilterFieldSuggestion,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';
import { Grid } from '@dynatrace/strato-components/layouts';
import { PlayIcon, RefreshIcon } from '@dynatrace/strato-icons';

const keySuggestions = [
  { value: 'Age' },
  { value: 'Cluster' },
  { value: 'Container count' },
  { value: 'Health' },
  { value: 'Namespace' },
  { value: 'Namespace labels' },
  { value: 'Workload warning events' },
];

const valueSuggestions: Record<string, FilterFieldSuggestion[]> = {
  Health: [{ value: 'healthy' }, { value: 'unhealthy' }],
  Cluster: [
    { value: 'k8s-cluster-loadtest' },
    { value: 'k8s-cluster-loadtest-sm' },
    { value: 'k8s-cluster-e2e' },
    { value: 'aws-topology' },
    { value: 'local-dev' },
  ],
  'Workload warning events': [{ value: 'yes' }, { value: 'no' }],
  Namespace: [
    { value: 'kube-public' },
    { value: 'kube-scheduler' },
    { value: 'local-dev-namespace-1' },
    { value: 'local-dev-namespace-2' },
    { value: 'local-dev-namespace-3' },
  ],
  'Namespace labels': [
    { value: 'kubernetes.io/metadata.name : ab-cd-1' },
    { value: 'kubernetes.io/metadata.name : kube-public' },
  ],
};

/**
 * Shows the example of the FilterField with async suggestions.
 */
const AsyncSuggestions = () => {
  const [value, setValue] = useState('Health = healthy ');
  const [submittedValue, setSubmittedValue] = useState(value);

  const getSuggestions: FilterFieldSuggestionsCallback = useCallback(
    async (state) => {
      if (state === undefined) {
        return;
      }

      const { currentTokens, currentStatement, signal } = state;

      await new Promise((resolve) => setTimeout(resolve, 2000));
      if (signal.aborted) {
        return;
      }

      const matches = (
        candidates: FilterFieldSuggestion[],
        token: FilterFieldValueNode,
      ) =>
        candidates.filter(
          (suggestion) =>
            isFilterFieldListNode(token) ||
            token.value === '' ||
            suggestion.value
              ?.toLowerCase()
              .includes(token.textValue.toLowerCase()),
        );

      const currentToken = currentTokens[0];
      if (currentToken === undefined) {
        return;
      }

      const { token, type } = currentToken;
      switch (type) {
        case 'key':
          return { key: { suggestions: matches(keySuggestions, token) } };
        case 'value':
          return {
            value: {
              suggestions: matches(
                valueSuggestions[currentStatement?.key?.value ?? ''] ?? [],
                token,
              ),
            },
          };
        default:
          return;
      }
    },
    [],
  );

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        setSubmittedValue(value);
      }}
    >
      <FormField>
        <Grid gridTemplateColumns="1fr auto" gap={4}>
          <FilterField
            aria-label="Filter data"
            defaultValue={value}
            onChange={setValue}
            // highlight-next-line
            onSuggest={getSuggestions}
            autoSuggestions
          />
          <Button
            variant={value !== submittedValue ? 'accent' : 'emphasized'}
            color={value !== submittedValue ? 'primary' : 'neutral'}
            type="submit"
          >
            <Button.Prefix>
              {value === submittedValue ? <RefreshIcon /> : <PlayIcon />}
            </Button.Prefix>
            {value === submittedValue ? 'Refresh' : 'Update'}
          </Button>
        </Grid>
        <FormFieldMessages />
      </FormField>
    </form>
  );
};
```

`FilterField` manages the request lifecycle:

- **Cancellation.** `state.signal` is aborted when a newer request supersedes the call, when the overlay closes, when the `onSuggest` identity changes, and on unmount. Forward it to `fetch` to cancel outdated requests. `FilterField` drops stale and aborted responses either way.
- **Debounce.** `FilterField` debounces async requests by 300 ms by default. Set `asyncDebounce` to a number of milliseconds, or to an object such as `{ suggestions: 300, validation: 500 }` to set suggestions and validation independently. A value of `0` turns debouncing off. A call is only debounced when the previous call of the same kind returned a `Promise`, and the first suggestion request for a fresh token is always sent immediately. A synchronous `onSuggest`, `validateValue`, or `validateStatement` is therefore called right away on every edit. `validateValue` and `validateStatement` run together in one validation pass: once any call in a pass returned a `Promise`, the next pass is debounced as a whole, including its synchronous calls. The static `validatorMap` rules are always checked immediately.
- **Errors.** If the `Promise` rejects or `onSuggest` throws, the overlay shows a retry suggestion. Selecting it calls `onSuggest` again. The error is logged with the Strato logger so you can see why the request failed. Rejections with an `AbortError` aren't logged.
- **Caching.** `FilterField` caches the results per key or value. When the user returns to a token, the cached suggestions show while a fresh request runs. The cache is cleared whenever the `onSuggest` identity changes, so memoize it with `useCallback`.
- **Merging.** Async suggestions merge with the suggestions from the `validatorMap`. An async suggestion replaces a static one that applies the same value, in place.
- **Closing the overlay.** `state` is `undefined` when the overlay closes. Guard for it.

Suggestions reset per token. When the cursor moves from the key to the value, `FilterField` discards the suggestions that `onSuggest` returned for the key, including value suggestions you returned in the same call. Return the suggestions that belong to the current token, and cache the data you load.

### Use a data fetching library

If you use a library that deduplicates concurrent requests by key, such as React Query or SWR, don't pass `state.signal` to the shared request. When `FilterField` supersedes a call, it aborts that call's signal. A later call with the same key reuses the request that is already running instead of starting its own, so the abort cancels the request for that call too, and no suggestions appear. Use the signal of the library instead. In React Query, that's the `signal` of the query function, which aborts only when no caller is left. `FilterField` drops stale results regardless.

**AsyncSuggestionsReactQuery**

```tsx
import {
  QueryClient,
  QueryClientProvider,
  useQueryClient,
} from '@tanstack/react-query';
import { useCallback, useState } from 'react';

import {
  FilterField,
  type FilterFieldSuggestion,
  type FilterFieldSuggestionsCallback,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';

const allServices = ['checkout', 'cart', 'catalog', 'payments', 'search'];

const fetchServices = (search: string, signal: AbortSignal) =>
  new Promise<FilterFieldSuggestion[]>((resolve, reject) => {
    const timer = setTimeout(
      () =>
        resolve(
          allServices
            .filter((service) => service.includes(search.toLowerCase()))
            .map((service) => ({ value: service })),
        ),
      800,
    );
    signal.addEventListener('abort', () => {
      clearTimeout(timer);
      reject(new Error('aborted'));
    });
  });

const FilterFieldWithQuery = () => {
  const [value, setValue] = useState('');
  const queryClient = useQueryClient();

  const onSuggest: FilterFieldSuggestionsCallback = useCallback(
    async (state) => {
      if (!state?.suggestionTypes.includes('value')) {
        return;
      }

      const search = state.currentTokens[0]?.token.textValue ?? '';
      const suggestions = await queryClient.fetchQuery({
        queryKey: ['services', search],
        // highlight-start
        // React Query's own signal, not `state.signal`: when identical requests
        // are deduplicated, binding the shared fetch to one caller's signal
        // could cancel a fetch another caller is still awaiting.
        queryFn: ({ signal }) => fetchServices(search, signal),
        // highlight-end
        staleTime: 60_000,
      });

      return { value: { suggestions } };
    },
    [queryClient],
  );

  return (
    <FormField>
      <FilterField
        aria-label="Filter data"
        value={value}
        onChange={setValue}
        // highlight-next-line
        onSuggest={onSuggest}
        autoSuggestions
      />
      <FormFieldMessages />
    </FormField>
  );
};

/**
 * Shows async suggestions backed by React Query.
 */
const AsyncSuggestionsReactQuery = () => {
  const [queryClient] = useState(() => new QueryClient());

  return (
    <QueryClientProvider client={queryClient}>
      <FilterFieldWithQuery />
    </QueryClientProvider>
  );
};
```
