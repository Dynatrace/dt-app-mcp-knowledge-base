## 2. Build the connection form

The connection form is a React component that you implement with your service-specific fields. The package provides `ConnectionSettingFormIntent`, which wraps your form and handles the add-on intent lifecycle. It stores credentials through the App Settings API and closes the overlay on confirm or cancel.

The package doesn't bundle `@dynatrace-sdk/addons` and `@dynatrace-sdk/navigation`. Install them separately if you haven't already:

```bash untestable
npm install @dynatrace-sdk/addons @dynatrace-sdk/navigation
```

### Define your connection form component

Build a form component that renders the fields matching your schema. The validation rules in the form must match the constraints in the schema. Use Strato form components such as `TextInput` for standard text fields and `SecretInput` for secret fields. The `mode` prop is `'CREATE'`, `'EDIT'`, or `'VIEW'` and tells the form which state it's in. The package doesn't export a type for it, so declare the union in your own props.
With `SecretInput`, users can change non-secret fields without entering the secret again.

```tsx title="ui/app/components/MyThirdPartyServiceConnectionForm.tsx" untestable
import { FormField, FormFieldMessages, Label, TextInput, SecretInput } from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';
import React, { useEffect, useRef } from 'react';
import { Controller, useFormContext } from 'react-hook-form';

interface ConnectionValue {
  name: string;
  url: string;
  token: string | undefined;
}

interface MyThirdPartyServiceConnectionFormProps {
  mode: 'CREATE' | 'EDIT' | 'VIEW';
}

export const MyThirdPartyServiceConnectionForm = ({ mode }: MyThirdPartyServiceConnectionFormProps) => {
  const {
    control,
    trigger,
    formState: { dirtyFields, touchedFields },
  } = useFormContext<ConnectionValue>();

  const readOnly = mode === 'VIEW';
  const isEditMode = mode === 'EDIT';

  // In edit mode, changing the URL requires the user to enter the token again.
  const requiresResubmission = Boolean(dirtyFields.url);
  const isTokenTouched = Boolean(touchedFields.token);

  // Read the latest values through refs so that `validate` never uses stale state.
  const requiresResubmissionRef = useRef(requiresResubmission);
  const isTokenTouchedRef = useRef(isTokenTouched);
  useEffect(() => {
    requiresResubmissionRef.current = requiresResubmission;
    isTokenTouchedRef.current = isTokenTouched;
  }, [requiresResubmission, isTokenTouched]);

  return (
    <Flex gap={16} flexDirection="column">
      <FormField id="name" required>
        <Label>Connection name</Label>
        <Controller
          control={control}
          name="name"
          rules={{
            required: 'Name is required',
            minLength: { value: 1, message: 'Name has to be between 1 and 50 characters long' },
            maxLength: { value: 50, message: 'Name has to be between 1 and 50 characters long' },
          }}
          render={({ field: { ref, ...field }, fieldState: { error } }) => (
            <>
              <TextInput {...field} readOnly={readOnly} ref={(rf) => ref(rf?.inputRef)} />
              <FormFieldMessages>
                {error ? <FormFieldMessages.Item variant="error">{error.message}</FormFieldMessages.Item> : null}
              </FormFieldMessages>
            </>
          )}
        />
      </FormField>
      <FormField id="url" required>
        <Label>URL</Label>
        <Controller
          control={control}
          name="url"
          rules={{
            required: 'URL is required',
            maxLength: { value: 100, message: 'URL has to be between 1 and 100 characters long' },
            pattern: {
              value: /^https:\/\/.*[^/]$/,
              message: 'The URL must start with https:// and must not end with a slash',
            },
          }}
          render={({ field: { ref, ...field }, fieldState: { error } }) => (
            <>
              <TextInput {...field} readOnly={readOnly} ref={(rf) => ref(rf?.inputRef)} />
              <FormFieldMessages>
                {error ? <FormFieldMessages.Item variant="error">{error.message}</FormFieldMessages.Item> : null}
              </FormFieldMessages>
            </>
          )}
        />
      </FormField>
      <FormField id="token" required>
        <Label>API token</Label>
        <Controller
          control={control}
          name="token"
          rules={{
            required: 'Token is required',
            minLength: { value: 5, message: 'Token has to be between 5 and 500 characters long' },
            maxLength: { value: 500, message: 'Token has to be between 5 and 500 characters long' },
            validate: () =>
              isEditMode && requiresResubmissionRef.current && !isTokenTouchedRef.current
                ? 'For security reasons, re-enter the token to save the new configuration.'
                : undefined,
          }}
          render={({ field: { ref, ...field }, fieldState: { error, isDirty } }) => (
            <>
              <SecretInput
                {...field}
                value={isEditMode && !isDirty ? null : field.value}
                readOnly={readOnly}
                ref={(rf) => ref(rf?.inputRef)}
                onChange={(val) => {
                  field.onChange(val);
                  if (error) void trigger(field.name);
                }}
              />
              <FormFieldMessages>
                {error ? (
                  <FormFieldMessages.Item variant="error">{error.message}</FormFieldMessages.Item>
                ) : (
                  <FormFieldMessages.Item variant="hint">Enter your API token.</FormFieldMessages.Item>
                )}
              </FormFieldMessages>
            </>
          )}
        />
      </FormField>
    </Flex>
  );
};
```
