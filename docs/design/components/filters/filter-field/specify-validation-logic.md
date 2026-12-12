## Specify validation logic

To validate a value according to a custom logic, set `validateValue` on a key in the `keyPredicates` array. It's called with the `currentStatement`, the `filterFieldValue`, and an `AbortSignal`, and only for statements that already have a value. Return one of the following:

- `true` if the value is valid.
- `false` if the value is invalid. `FilterField` shows its default error message.
- A `FilterFieldValidationError` with your own message if the value is invalid.

To validate keys, comparison operators, whole statements, or several statements at once, for example to detect duplicate keys, set `validateStatement` on the `validatorMap`. It additionally receives the `syntaxTree` and returns `true`, `false`, or an array of `FilterFieldValidationError`s. Set the `target` of an error to choose which part of the statement is marked. Without a `target`, the whole statement is marked. When you provide `validateStatement`, the `exhaustive` option is ignored, because `validateStatement` may still allow a key not enumerated in the `validatorMap`.

`FilterField` marks the affected nodes in the syntax tree and shows the message in a tooltip. Both functions can be synchronous or return a `Promise`, for example to validate against a backend. While a request is pending, the `FilterField` shows a loading state and reports the validity as `pending`. If a call rejects or throws, `FilterField` skips it and the token stays valid, so an unreachable backend doesn't block the user. Async calls are debounced and receive an `AbortSignal`, as described in [Load suggestions asynchronously](#load-suggestions-asynchronously).

**ValidatorMapValidatorFunction**

```tsx
import { useEffect, useRef } from 'react';

import {
  type FilterFieldValidatorMap,
  FilterField,
  FilterFieldValidationError,
} from '@dynatrace/strato-components/filters';
import {
  type FormControlWithOverlayRef,
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';

const defaultValue = 'IPAddress = 0.0.0.0 IPAddress = 127.0.0.1.0 ';

const ipAddressRegex = /^((25[0-5]|(2[0-4]|1\d|[1-9]|)\d)\.?\b){4}$/;

const validatorMap: FilterFieldValidatorMap = {
  keyPredicates: [
    {
      key: 'IPAddress',
      // highlight-next-line
      validateValue: ({ currentStatement }) =>
        ipAddressRegex.test(String(currentStatement.value?.value))
          ? true
          : new FilterFieldValidationError(
              'Invalid filter value. A full IP address is required for this key.',
            ),
    },
  ],
};

const ValidatorMapValidatorFunction = () => {
  const filterFieldRef = useRef<FormControlWithOverlayRef>(null);
  useEffect(() => {
    filterFieldRef.current?.validate();
  }, []);

  return (
    <FormField>
      <FilterField
        aria-label="Filter data"
        ref={filterFieldRef}
        defaultValue={defaultValue}
        validatorMap={validatorMap}
        autoSuggestions
      />
      <FormFieldMessages />
    </FormField>
  );
};
```

**AsyncValidation**

```tsx
import { useMemo, useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import type { Validity } from '@dynatrace/strato-components/core';
import {
  FilterField,
  FilterFieldValidationError,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';
import { Grid } from '@dynatrace/strato-components/layouts';

const takenHostnames = ['api-prod', 'db-prod'];

const wait = (milliseconds: number, signal: AbortSignal) =>
  new Promise<void>((resolve, reject) => {
    const timer = setTimeout(resolve, milliseconds);
    signal.addEventListener('abort', () => {
      clearTimeout(timer);
      reject(new Error('aborted'));
    });
  });

/**
 * Shows async validation with `validateValue` and `validateStatement` inside a form.
 */
const AsyncValidation = () => {
  const [value, setValue] = useState('hostname = api-prod ');
  const [appliedValue, setAppliedValue] = useState<string>();
  const [validity, setValidity] = useState<Validity>('valid');

  const validatorMap = useMemo<FilterFieldValidatorMap>(
    () => ({
      keyPredicates: [
        {
          key: 'hostname',
          validateValue: async ({ currentStatement, signal }) => {
            await wait(800, signal);
            return takenHostnames.includes(
              String(currentStatement.value?.value),
            )
              ? new FilterFieldValidationError(
                  'This hostname is already taken.',
                  { target: 'value' },
                )
              : true;
          },
        },
        { key: 'environment', valuePredicate: ['prod', 'staging'] },
      ],
      validateStatement: async ({ currentStatement, signal }) => {
        await wait(400, signal);
        const isLegacyKey = currentStatement.key?.value.trim() === 'legacy';
        return isLegacyKey
          ? [
              new FilterFieldValidationError('The "legacy" key was retired.', {
                target: 'key',
              }),
            ]
          : true;
      },
    }),
    [],
  );

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        if (validity === 'valid') {
          setAppliedValue(value);
        }
      }}
    >
      <FormField>
        <Grid gridTemplateColumns="1fr auto" gap={4}>
          <FilterField
            aria-label="Filter data"
            value={value}
            onChange={setValue}
            // highlight-next-line
            validatorMap={validatorMap}
            onValidityChange={(state) => setValidity(state.validity)}
            onFilter={async ({ value: submittedValue, validationResult }) => {
              // highlight-next-line
              const result = await validationResult;
              if (result.validity === 'valid') {
                setAppliedValue(submittedValue);
              }
            }}
            autoSuggestions
          />
          <Button type="submit" disabled={validity === 'pending'}>
            {validity === 'pending' ? 'Validating…' : 'Apply'}
          </Button>
        </Grid>
        <FormFieldMessages />
      </FormField>
      <p>Applied filter: {appliedValue ?? 'none'}</p>
    </form>
  );
};
```

With JSONPath keys, the `validateValue` of the root key validates all its paths. For `attribute$.foo[0]`, the `currentStatement.key` is the JSONPath node with the key in `root` and the path in `path`.

Pass only pure or cached functions and memoize the `validatorMap` (for example with `useMemo`). `FilterField` compares functions by identity, so a `validatorMap` with new functions on every render restarts validation each time and can cause a render loop if the parent re-renders on `onChange`. Avoid calling `convertStringToFilterFieldTree` in combination with a `validatorMap` inside a validator function, as this may cause infinite loops.
