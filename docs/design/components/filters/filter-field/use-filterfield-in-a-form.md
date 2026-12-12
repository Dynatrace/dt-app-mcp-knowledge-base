## Use FilterField in a form

The user can submit a filter statement using `Enter` or `Ctrl / Cmd + Enter`. This triggers the `onFilter` callback. Clearing the `FilterField` calls `onChange`, but not `onFilter`.

When the `FilterField` is the only control in a form and no `onFilter` handler is set, `Enter` submits the form, the way a lone text input does. Setting `onFilter` takes that over: the callback fires and the form is not submitted, so one keystroke is handled once.

`FilterField` can be displayed in a form. By default, the form shows a set of error messages based on the entered value, rendered as tooltips. Use the `FormField` to make the error state visible and add an error message beneath the `FilterField`. Learn about using the [FormField](https://developer.dynatrace.com/design/components/forms/FormField.md).

To provide the same functionality for pointer users, add a dedicated button next to the `FilterField`, as outlined in [Usage](https://developer.dynatrace.com/design/components/filters/FilterField/usage.md).

**FormValidation**

```tsx
import { useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import { FilterField } from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';
import { Grid } from '@dynatrace/strato-components/layouts';
import { PlayIcon, RefreshIcon } from '@dynatrace/strato-icons';

const FormValidation = () => {
  const [value, setValue] = useState('');
  const [submittedValue, setSubmittedValue] = useState(value);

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
            value={value}
            onChange={setValue}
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

### Read the validity on submit

`onFilter` fires immediately, also while async validation is pending. Its `validity` is then `'pending'`, and `validationResult` is a `Promise` that resolves with the settled validity once async validation and key resolution finish. `isValid` is deprecated. It does not wait for async validation, so it can still be `true` while validation is pending.

Gate your request on the settled validity:

```tsx
<FilterField
  onFilter={async ({ value, validationResult, abortSignal }) => {
    const { validity } = await validationResult;
    if (validity === 'valid') {
      await fetchData(value, { signal: abortSignal });
    }
  }}
/>
```

If the user edits the filter before validation settles, `validationResult` resolves with `'aborted'`. A `'valid'` result therefore always describes the submitted `value`, and the example above skips the request for text that never passed validation.

If you validate with synchronous validators only, `isValid` and `validity` agree on the syntax and the `validatorMap` rules, because synchronous validators never make the validity `pending`. They can still differ, for example with `required` and an empty value: `isValid` is `true`, while `validity` is `'invalid'`. To fetch data only for a complete, valid filter, gate on `validity` or `validationResult`. With async validators, use `validity` or `validationResult` as well.

The `isValid` argument of `onChange` covers the syntax and the static `validatorMap` rules, not `validateValue` and `validateStatement`.
