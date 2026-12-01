## Validate a step

The `Stepper` does not validate values. Your app owns the validation rules and the errors. To report a result, write a status to the step with `setStatus` from `useStep`. The status has a `validity`, such as `valid` or `invalid`, and the `errors` that apply. An `invalid` status shows an error indicator in the step list. If the step has a `Stepper.ErrorMessage`, the step list shows that message in place of `Stepper.Hint`.

Steps are required by default. While a required step is `invalid`, the user cannot go to the next step. Set `required={false}` to make a step optional. An optional step never stops the user from moving on, and the step list marks it with an "Optional" label.

When the user presses Finish, the `Stepper` marks every required step that the user never visited as `invalid`. It then navigates to the first step that needs attention.

### Validate a field

To validate a field, use the validation of your form component and report its result to the step. In the Owner step of the example below, the email field is required and checks its format with `pattern`. When the field loses focus, its `onValidityChange` handler writes the result to the step with `setStatus`, and `FormFieldMessages.Item` shows the error next to the field.

A field the user never touched reports nothing, so the step has no status and the user can still go to the next step. To cover that case, the Owner step also checks the value in `onNext` and throws a `StepperRefusal` when the email is empty. The next section explains refusals. The Notes step is optional, so it never blocks Next.

**ValidateField**

```tsx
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

type Steps = {
  owner: { ownerEmail: string };
  notes: { notes: string };
};

const { Stepper, useStep } = createStepper<Steps>();

function OwnerEmailField() {
  const { values, status, setStatus } = useStep({
    id: 'owner',
    initialState: { ownerEmail: '' },
  });
  const hasInvalidFormat =
    values.ownerEmail !== '' &&
    status?.validity === 'invalid' &&
    status.errors.length === 0;

  return (
    <FormField required>
      <Label>Owner email</Label>
      <Stepper.Control name="ownerEmail">
        {(field) => (
          <TextInput
            value={field.value ?? ''}
            onChange={(value) => {
              field.onChange(value);
              if (status?.errors.length) {
                setStatus({ validity: 'valid', errors: [] });
              }
            }}
            // highlight-start
            pattern="[^\s@]+@[^\s@]+\.[^\s@]+"
            onValidityChange={({ errors }) =>
              setStatus({
                validity: errors.length > 0 ? 'invalid' : 'valid',
                errors: [],
              })
            }
            // highlight-end
          />
        )}
      </Stepper.Control>
      <FormFieldMessages>
        {status?.errors.map((error) => (
          <FormFieldMessages.Item
            key={error.message}
            variant="error"
            showImmediately
          >
            {error.message}
          </FormFieldMessages.Item>
        ))}
        {hasInvalidFormat && (
          <FormFieldMessages.Item variant="error" showImmediately>
            Enter a valid owner email.
          </FormFieldMessages.Item>
        )}
      </FormFieldMessages>
    </FormField>
  );
}

function NotesField() {
  useStep({ id: 'notes', initialState: { notes: '' } });

  return (
    <FormField>
      <Label>Notes</Label>
      <Stepper.Control name="notes">
        {(field) => (
          <TextInput value={field.value ?? ''} onChange={field.onChange} />
        )}
      </Stepper.Control>
      <FormFieldMessages />
    </FormField>
  );
}

function ValidateField() {
  return (
    <Stepper>
      <Stepper.Step
        id="owner"
        onNext={({ snapshot }) => {
          if (snapshot.owner.ownerEmail === '') {
            // highlight-next-line
            throw new StepperRefusal('Enter an owner email.');
          }
        }}
      >
        <Stepper.Title>Owner</Stepper.Title>
        <Stepper.Hint>Required, checked when you leave the field</Stepper.Hint>
        <Stepper.ErrorMessage>Enter a valid owner email</Stepper.ErrorMessage>
        <Stepper.Content>
          <OwnerEmailField />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="notes" required={false}>
        <Stepper.Title>Notes</Stepper.Title>
        <Stepper.Content>
          <NotesField />
        </Stepper.Content>
      </Stepper.Step>
    </Stepper>
  );
}
```

### Validate when the user moves on

Some checks can only run when the user moves on, such as asking a server whether a name is taken. To keep the user on the step after such a check fails, throw a `StepperRefusal` from `onNext` or `onComplete`. The `Stepper` sets the status of the step to `invalid` and tells screen reader users that the step needs attention.

The message you pass to the refusal is added to `errors` in the step status. The `Stepper` does not display that message itself. To show it, render `status.errors` from `useStep` as `FormFieldMessages.Item` entries next to the field.

The `invalid` status stays until you change it. When the user edits the value, clear the status with `setStatus`, or the error stays visible.

For checks that take time, such as a request to a server, return a promise from `onNext` or `onComplete`. While the promise is pending, the `Stepper` sets the status of the step to `pending`. The Next or Finish button shows a spinner and ignores presses, so you do not set the status or guard against a second press. Back stays active. When the promise settles, the `Stepper` restores the status the step had before. If the promise rejects with a `StepperRefusal`, the step becomes `invalid` as described above. If you write a new status with `setStatus` while the promise is pending, the `Stepper` keeps your status.

The example below has two checks. The Name step refuses the name "High CPU" right away. The Entity selector step returns a promise that asks a fake server whether the selector matches any entities, and refuses the selector when nothing matches.

**ValidationOnNext**

```tsx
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

type Steps = {
  name: { name: string };
  selector: { selector: string };
  done: Record<string, never>;
};

const { Stepper, useStep } = createStepper<Steps>();

function NameField() {
  const { status, setStatus } = useStep({
    id: 'name',
    initialState: { name: '' },
  });

  return (
    <FormField>
      <Label>Alert name</Label>
      <Stepper.Control name="name">
        {(field) => (
          <TextInput
            value={field.value ?? ''}
            onChange={(value) => {
              field.onChange(value);
              // The Stepper keeps the refusal until the app writes a new
              // status, so clear it as soon as the user edits the name.
              if (status?.validity === 'invalid') {
                setStatus({ validity: 'valid', errors: [] });
              }
            }}
          />
        )}
      </Stepper.Control>
      <FormFieldMessages>
        <FormFieldMessages.Item>
          Try "High CPU" to see a refusal.
        </FormFieldMessages.Item>
        {status?.errors.map((error) => (
          <FormFieldMessages.Item
            key={error.message}
            variant="error"
            showImmediately
          >
            {error.message}
          </FormFieldMessages.Item>
        ))}
      </FormFieldMessages>
    </FormField>
  );
}

function SelectorField() {
  const { status, setStatus } = useStep({
    id: 'selector',
    initialState: { selector: 'type("HOST")' },
  });

  return (
    <FormField>
      <Label>Entity selector</Label>
      <Stepper.Control name="selector">
        {(field) => (
          <TextInput
            value={field.value ?? ''}
            onChange={(value) => {
              field.onChange(value);
              if (status?.validity === 'invalid') {
                setStatus({ validity: 'valid', errors: [] });
              }
            }}
          />
        )}
      </Stepper.Control>
      <FormFieldMessages>
        <FormFieldMessages.Item>
          Try type("HOST") or type("SERVICE"). Anything else matches no
          entities.
        </FormFieldMessages.Item>
        {status?.errors.map((error) => (
          <FormFieldMessages.Item
            key={error.message}
            variant="error"
            showImmediately
          >
            {error.message}
          </FormFieldMessages.Item>
        ))}
      </FormFieldMessages>
    </FormField>
  );
}

function ValidationOnNext() {
  return (
    <Stepper>
      <Stepper.Step
        id="name"
        onNext={({ snapshot }) => {
          if (snapshot.name.name === 'High CPU') {
            // highlight-next-line
            throw new StepperRefusal(
              'An alert named "High CPU" already exists.',
            );
          }
        }}
      >
        <Stepper.Title>Name</Stepper.Title>
        <Stepper.Hint>Checked on Next</Stepper.Hint>
        <Stepper.ErrorMessage>Choose another name</Stepper.ErrorMessage>
        <Stepper.Content>
          <NameField />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step
        id="selector"
        // highlight-next-line
        onNext={async ({ snapshot }) => {
          // Fakes a request that asks the server whether the selector matches entities.
          await new Promise((resolve) => setTimeout(resolve, 1500));
          const { selector } = snapshot.selector;
          if (!['type("HOST")', 'type("SERVICE")'].includes(selector)) {
            throw new StepperRefusal(
              `The selector ${selector} matches no entities.`,
            );
          }
        }}
      >
        <Stepper.Title>Entity selector</Stepper.Title>
        <Stepper.Hint>Async check on Next</Stepper.Hint>
        <Stepper.ErrorMessage>Fix the entity selector</Stepper.ErrorMessage>
        <Stepper.Content>
          <SelectorField />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="done">
        <Stepper.Title>Done</Stepper.Title>
        <Stepper.Content>All checks passed. Select Finish.</Stepper.Content>
      </Stepper.Step>
    </Stepper>
  );
}
```
