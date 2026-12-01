## Use React Hook Form

If your form already uses React Hook Form, let it own the values and the validation, and use the `Stepper` only for the flow. In `onNext`, call `trigger` for the fields of the current step. When it reports a failure, throw a `StepperRefusal` so the `Stepper` keeps the user on the step.

Mirror every result to the step with `setStatus`, also when the check succeeds. The `Stepper` keeps a refused step `invalid` until you write a new status, and it reads that status after `onNext` has run. A `valid` status written during `onNext` lets the same press go to the next step. Without it, a step refused once keeps refusing, even after the user fixes the fields.

The example below is an alert wizard with two steps. React Hook Form validates the alert name on the first step and the owner email on the second.

**WithReactHookForm**

```tsx
import { Controller, useForm } from 'react-hook-form';

import {
  FormField,
  FormFieldMessages,
  Label,
  TextInput,
} from '@dynatrace/strato-components/forms';
import {
  createStepper,
  StepperRefusal,
} from '@dynatrace/strato-components/navigation';

type AlertSteps = {
  basics: Record<string, never>;
  owner: Record<string, never>;
};

type AlertForm = {
  name: string;
  ownerEmail: string;
};

const { Stepper, useStep } = createStepper<AlertSteps>();

function WithReactHookForm() {
  const { control, trigger } = useForm<AlertForm>({
    mode: 'onChange',
    defaultValues: { name: '', ownerEmail: '' },
  });
  const basics = useStep('basics');
  const owner = useStep('owner');

  // The Stepper keeps a refused step marked invalid until the app writes a
  // new status, so the result of every check is mirrored to the step. It reads
  // that status after onNext runs, so a valid result lets the same press
  // advance.
  const validateStep =
    ({ setStatus }: Pick<typeof basics, 'setStatus'>, field: keyof AlertForm) =>
    async () => {
      const valid = await trigger(field);
      setStatus({ validity: valid ? 'valid' : 'invalid', errors: [] });
      if (!valid) {
        throw new StepperRefusal();
      }
    };

  return (
    <Stepper onComplete={validateStep(owner, 'ownerEmail')}>
      <Stepper.Step id="basics" onNext={validateStep(basics, 'name')}>
        <Stepper.Title>Basics</Stepper.Title>
        <Stepper.ErrorMessage>Enter an alert name</Stepper.ErrorMessage>
        <Stepper.Content>
          <Controller
            name="name"
            control={control}
            rules={{ validate: (value) => !!value.trim() }}
            render={({ field }) => (
              <FormField required>
                <Label>Alert name</Label>
                <TextInput
                  value={field.value}
                  placeholder="High CPU on production hosts"
                  onChange={field.onChange}
                  onBlur={field.onBlur}
                />
                <FormFieldMessages />
              </FormField>
            )}
          />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="owner">
        <Stepper.Title>Owner</Stepper.Title>
        <Stepper.ErrorMessage>Enter a valid email</Stepper.ErrorMessage>
        <Stepper.Content>
          {/* highlight-start */}
          <Controller
            name="ownerEmail"
            control={control}
            rules={{ required: true, pattern: /^[^\s@]+@[^\s@]+\.[^\s@]+$/ }}
            render={({ field, fieldState: { error } }) => (
              <FormField required>
                <Label>Owner email</Label>
                <TextInput
                  value={field.value}
                  placeholder="platform-team@example.com"
                  onChange={field.onChange}
                  onBlur={field.onBlur}
                />
                <FormFieldMessages>
                  {error && (
                    <FormFieldMessages.Item variant="error" showImmediately>
                      Enter a valid owner email.
                    </FormFieldMessages.Item>
                  )}
                </FormFieldMessages>
              </FormField>
            )}
          />
          {/* highlight-end */}
        </Stepper.Content>
      </Stepper.Step>
    </Stepper>
  );
}
```

The `snapshot` passed to `onNext` and `onComplete` only contains fields that are wrapped in `Stepper.Control` or written with `setStepData`. Fields that only React Hook Form knows do not appear in it, so read those values from React Hook Form instead.
