## Opt-in features in this release

1. AI assist for FilterField
2. Nested keys for FilterField
3. Async suggestions, validation, and key resolution for FilterField
4. `Video` for native video elements

---

> **Opt-in feature:** AI assist for FilterField. No existing code requires migration.

**Detect.** Find every `FilterField` from `@dynatrace/strato-components/filters` that has a `validatorMap` and is used to filter data that users describe in domain terms, such as logs, entities or spans. Include aliased imports and local wrappers around `FilterField`. Skip fields that already set `aiAssist`, and fields with a free-form `validatorMap` that has no keys. If you cannot tell whether a field filters such data, list it as uncertain and do not propose a change.

**Propose.** Set `aiAssist` on the field, either to `true` or to a `FilterFieldAiProps` object:

```tsx
// Before
<FilterField validatorMap={validatorMap} onChange={setValue} />

// After
<FilterField
  validatorMap={validatorMap}
  aiAssist={{
    conversationStarters: ['Errors from the checkout service'],
    supplementaryContext: 'A bare service name refers to `service.name`.',
  }}
  onChange={setValue}
/>
```

**Ask.** For each match, show `file:line` and the diff. Tell the consumer that the app needs the `davis-copilot:conversations:execute` scope and the `@dynatrace-sdk/client-davis-copilot` package, and that the field renders no button without them. Tell them that the button adds a trigger next to the field, so screenshot tests of that screen will change, and that results arrive through `onChange` like any other edit. Offer to apply the change to all matches, to selected ones or to none.

---

> **Opt-in feature:** Nested keys for FilterField. No existing code requires migration. Without `parserConfig.nestedKeysConversion`, runtime behavior doesn't change, but some public types are wider and can need type updates, see the last two points under **Ask**.

**Detect.** Find every `FilterField` from `@dynatrace/strato-components/filters`, including aliased imports and local wrappers, whose `validatorMap.keyPredicates` describe container data:

- keys whose field holds a record (for example `dt.metadata`),
- groups of flat keys that share a tag or label prefix (for example `aws.tags.env`, `aws.tags.team`, or `k8s.namespace.label.app`),
- keys whose field holds an array (for example `process.technology`).

Skip a `FilterField` whose keys are all scalar fields. If you cannot tell from the code or the data source whether a field is a record, tag container, or array, list it as uncertain and do not propose a change.

**Propose.** Enable the flag and declare each container with `valueType: 'Record'`, `'Tag'`, or `'Array'`. List known subkeys in `subkeys`, set `exhaustive: false` to accept subkeys that aren't listed, and set `elementType` for arrays:

```tsx
// Before
<FilterField
  validatorMap={{
    keyPredicates: [
      { key: 'aws.tags.env', valueType: 'String' },
      { key: 'aws.tags.team', valueType: 'String' },
      { key: 'process.technology', valueType: 'String' },
    ],
  }}
/>

// After
<FilterField
  parserConfig={{ nestedKeysConversion: true }}
  validatorMap={{
    keyPredicates: [
      {
        key: 'aws.tags',
        valueType: 'Tag',
        exhaustive: false,
        subkeys: [
          { key: 'env', valueType: 'String' },
          { key: 'team', valueType: 'String' },
        ],
      },
      { key: 'process.technology', valueType: 'Array', elementType: 'String' },
    ],
  }}
/>

convertFilterFieldTreeToDql(tree, { validatorMap });
```

Records use bracket notation and can nest:

```tsx
{
  key: 'dt.metadata',
  valueType: 'Record',
  subkeys: [
    'operator_version',
    { key: 'config', valueType: 'Record', subkeys: ['region'] },
  ],
}
```

**Ask.** For each match, show `file:line` and the diff. Tell the consumer that:

- a key with subkeys (`dt.metadata[operator_version]`, `process.technology[0]`, or a path under a declared `'Tag'` such as `aws.tags.env`) produces a `Subkey` node with `root` and `subkeys` instead of a `Key` node. A bare container key, such as `process.technology = Java`, stays a `Key` node. Code that reads `statement.key.value` or switches on `statement.key.type` needs to handle the `Subkey` type,
- pass the same `validatorMap` to `convertFilterFieldTreeToDql` and `enrichFilterFieldTreeWithDql` (`FilterFieldDqlOptions.validatorMap`). Without it, `key = value` on an `'Array'` key compares like any other key and no contains check is produced,
- a dot key is only split into subkeys if its root is declared as `'Tag'`. Undeclared dot keys stay flat keys (unchanged),
- `FilterFieldPrimitive` now includes `'Record'`, `'Array'`, and `'Tag'`, and the key and leaf node unions include `Subkey` even with the flag off. Exhaustive `Record<FilterFieldPrimitive, …>` maps and `switch` statements over these types need new cases to type-check,
- the syntax tree `version` is now `'008'` for every tree. Code that compares it, for example for stored filters, needs to accept `'008'`.

Offer to apply the change to all matches, to selected ones, or to none.

---

On a `DataTable` from `@dynatrace/strato-components` with a row selection limit (`selectableRows={{ limit: ... }}`), the label of the select all checkbox no longer says "all" and ends with the limit: "Select rows on current page (limit: 3)", or "Select rows in the table (limit: 3)" when `selectAllBehavior` is `'all'`. The "Deselect all rows" label and the labels of tables without a limit are unchanged.

Update tests that find the select all checkbox by its label on such tables. Exact strings such as `getByLabelText('Select all rows on current page')` become `getByLabelText('Select rows on current page (limit: 3)')`, and a regular expression such as `/select all rows/i` can become `/^(de)?select (all )?rows/i`. The row selection helpers of `getDataTableHelper` from `@dynatrace/strato-components-testing` find the checkbox by either label from this release on.

---

> **Opt-in feature:** Async suggestions, validation, and key resolution for FilterField. No existing code requires migration.

**Detect.** Find every `FilterField` from `@dynatrace/strato-components/filters`, including aliased imports and local wrappers around it. A usage is relevant when it loads data from a backend for any of these purposes:

- Its `onSuggest` callback fetches suggestions, or builds them from a request.
- Its `validatorMap` validates a value or a statement against a backend, or looks up the configuration of keys that are not known upfront.
- Its `onFilter` handler sends the submitted filter to a backend.

Skip usages with only static suggestions and static validation. If you cannot tell whether a callback performs a request, for example because it calls a helper from another module, list the usage as uncertain and do not propose a change.

**Propose.** Apply the matching change to each relevant usage. Synchronous `onSuggest` callbacks are never debounced, so changing them is not required.

Async suggestions: return a `Promise` of grouped suggestions from `onSuggest` and forward the provided `signal` to the request. `FilterField` debounces requests (the first request for a fresh token is sent immediately), cancels superseded requests through the `AbortSignal`, and ignores stale, aborted, or failed responses, so a failed request never removes suggestions that are already shown. `asyncDebounce` tunes the delay, and `0` disables debouncing.

```tsx
import { FilterField } from '@dynatrace/strato-components/filters';

<FilterField
  asyncDebounce={300}
  onSuggest={async (state) => {
    // `state` is undefined when the overlay closes.
    if (!state) {
      return;
    }
    const response = await fetch(
      `/api/suggest?q=${encodeURIComponent(state.value)}`,
      { signal: state.signal },
    );
    return toGroupedSuggestions(await response.json());
  }}
/>;
```

Async validation: use the per-key `validateValue` and the map-level `validateStatement` in the `validatorMap`. They share the lifecycle of async suggestions (tunable through `asyncDebounce.validation`), and a rejected validation never marks a token invalid. `validateValue` sits next to the key's `valuePredicate` and is only called once the statement has a value. `validateStatement` also receives the whole syntax tree and can target the key, the comparison operator, the value, or the whole statement. When `validateStatement` is provided, it is the source of truth for keys and `exhaustive` is ignored. Pass the `validatorMap` with stable function identities, because a new function counts as a change of the map. Async validation results do not affect `isValid` in `onChange`.

```tsx
import {
  FilterField,
  FilterFieldValidationError,
} from '@dynatrace/strato-components/filters';

// Define the validators outside the component or memoize them (`useMemo`):
// a new function identity counts as a change of the `validatorMap`.
const validatorMap = {
  keyPredicates: [
    {
      key: 'trace_id',
      valuePredicate: recentTraceIds,
      validateValue: async ({ currentStatement, signal }) =>
        (await isKnownTrace(currentStatement.value?.value, signal)) ||
        new FilterFieldValidationError('Unknown trace id'),
    },
  ],
  validateStatement: async ({ currentStatement, signal }) =>
    // Return an array of `FilterFieldValidationError`s; `[]` or `true` means valid.
    verifyStatement(currentStatement, { signal }),
};

<FilterField validatorMap={validatorMap} />;
```

Dynamic keys: `validatorMap.resolveKey` resolves the configuration of keys that are not declared in `keyPredicates`, which enables operator narrowing, value suggestions, and validation for dynamically loaded keys. A key for which `resolveKey` returns `undefined` is invalid with `exhaustive: true`, and a rejected lookup is retried on the next edit or cursor move. The result is cached per key, so memoize `resolveKey`. Changing its identity clears the cache and aborts in-flight calls.

```tsx
const resolveKey = useCallback(async (key: string, signal: AbortSignal) => {
  const schema = await fetchKeySchema(key, { signal });
  return (
    schema && {
      valueType: schema.valueType,
      comparisonOperators: schema.operators,
    }
  );
}, []);

<FilterField validatorMap={{ resolveKey }} />;
```

Waiting for async validity: `onFilter` now receives `validity`, `validationResult`, and `abortSignal`, and can return a promise, which keeps `abortSignal` active until it settles. `FilterField` aborts `abortSignal` when the user submits again before the promise settles or when the filter field unmounts. A rejection of an aborted call, such as the `AbortError` of a `fetch` that received the signal, is ignored. Any other rejection is not handled by `FilterField`. `validity` is `'pending'` while validation is still running, and `validationResult` never resolves to `'pending'`. `isValid` covers the syntax, the static rules, and the errors that `validateValue` and `validateStatement` have reported so far. It is not `false` while async validation or `resolveKey` is pending, so a handler that waits for async validation must use `validationResult`.

```tsx
<FilterField
  onFilter={async ({ value, validationResult, abortSignal }) => {
    const { validity } = await validationResult;
    if (validity !== 'valid' || abortSignal.aborted) {
      return;
    }
    await fetchResults(value, { signal: abortSignal });
  }}
/>
```

Reporting validity to forms: `onValidityChange` now receives a `FilterFieldValidationState`, which adds `syntaxTree` and `validity` (`'valid' | 'invalid' | 'pending' | 'aborted'`) to the `ValidationState`, and fires whenever async validation or key resolution goes pending or settles. Async errors appear in this state as one generic syntax error. The message of each token is available in `validationResult` of `onFilter`.

```tsx
<FilterField
  onValidityChange={({ validity, syntaxTree }) => {
    if (validity === 'pending') {
      return;
    }
    handleValidity(validity, syntaxTree);
  }}
/>
```

Custom suggestion props: `FilterFieldSuggestion` objects returned from `onSuggest` accept the common compound props, such as `data-testid` and `className`.

**Ask.** For each match, show `file:line` and the diff, and tell the consumer about these side effects:

- `onValidityChange` now also fires when validation goes pending or settles, so handlers that assumed one call per edit run more often.
- An enclosing `Form` from `@dynatrace/strato-components/forms` reports `'pending'` while the filter field validates.
- Async requests are debounced, so their results can appear after a short delay.
- The `onSuggest` callback is now typed to return grouped suggestions, a `Promise` of them, or nothing. A shorthand callback that returns another value, such as `(state) => calls.push(state.value)`, no longer compiles. Wrap its body in a block: `(state) => { calls.push(state.value); }`.
- `isValid` in `onFilter` now includes the errors that `validateValue` and `validateStatement` have reported so far.

Offer to apply the change to all matches, to selected ones, or to none.

---

> **Opt-in feature:** `Video` for native video elements. No existing code requires migration.

**Detect.** Find every native `<video>` element in JSX, including the ones in the `Visual` slot of `Microguide` and `FeatureHighlight` from `@dynatrace/strato-components/content`. Include local wrappers around `<video>`. Skip any `<video>` that has several `<source>` children, uses adaptive streaming such as HLS or DASH through a player library, or is controlled by a third-party player, because `Video` takes a single `src`. If you cannot tell whether a `<video>` fits, list it as uncertain and do not propose a change.

**Propose.** Replace the native element with the `Video` from `@dynatrace/strato-components/content`. Move the URL of a single `<source>` child to `src`, move a `<track>` child to `Video.Track`, and keep an existing `poster`. `Video` shows the controls by default, so pass `controls={false}` if the native element has no `controls` attribute:

```tsx
// Before
<video src="/teaser.mp4" poster="/teaser.png" controls>
  <track kind="captions" src="/teaser.en.vtt" srcLang="en" label="English" />
</video>

// After
<Video src="/teaser.mp4" poster="/teaser.png">
  <Video.Track kind="captions" src="/teaser.en.vtt" srcLang="en" label="English" />
</Video>
```

To open the video in a modal, pass `lightbox={{ title: '...' }}` and a `poster`.

**Ask.** Tell the consumer that `Video` plays inline on iPhone by default and sets `preload` to `"none"` when a `poster` is set. With `autoPlay` and no `lightbox`, it also mutes the video by default. With a `lightbox`, the video loads only when the modal opens. If an element has no `poster`, tell the consumer that adding one makes only the poster load until the user presses play, and ask for the image URL. Do not invent one. Offer to apply the change to all matches, to selected ones or to none.
