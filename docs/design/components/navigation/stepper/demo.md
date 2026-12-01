## Demo

The `Stepper` shows the steps as a list you can navigate, the content of the current step, and a footer with Back, Next, and Finish buttons.

**Basic**

```tsx
import {
  FormField,
  FormFieldMessages,
  Label,
  TextInput,
} from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';
import { createStepper } from '@dynatrace/strato-components/navigation';

type AlertSteps = {
  basics: { name: string | null; ownerEmail: string | null };
  notification: { recipient: string | null };
  escalation: { contact: string | null };
};

const { Stepper, useStepper } = createStepper<AlertSteps>();

function BasicsStep() {
  return (
    <Flex flexDirection="column" gap={16}>
      <FormField>
        <Label>Alert name</Label>
        <Stepper.Control name="name">
          {(field) => (
            <TextInput
              value={field.value}
              placeholder="High CPU on production hosts"
              onChange={field.onChange}
            />
          )}
        </Stepper.Control>
        <FormFieldMessages />
      </FormField>
      <FormField>
        <Label>Owner email</Label>
        <Stepper.Control name="ownerEmail">
          {(field) => (
            <TextInput
              value={field.value}
              placeholder="platform-team@example.com"
              onChange={field.onChange}
            />
          )}
        </Stepper.Control>
        <FormFieldMessages />
      </FormField>
    </Flex>
  );
}

function NotificationStep() {
  return (
    <FormField>
      <Label>Recipient</Label>
      <Stepper.Control name="recipient">
        {(field) => (
          <TextInput
            value={field.value ?? ''}
            placeholder="on-call@example.com"
            onChange={field.onChange}
          />
        )}
      </Stepper.Control>
      <FormFieldMessages />
    </FormField>
  );
}

function EscalationStep() {
  return (
    <FormField>
      <Label>Escalation contact</Label>
      <Stepper.Control name="contact">
        {(field) => (
          <TextInput
            value={field.value ?? ''}
            placeholder="manager@example.com"
            onChange={field.onChange}
          />
        )}
      </Stepper.Control>
      <FormFieldMessages />
    </FormField>
  );
}

function Basic() {
  const ownerEmail = useStepper(
    (store) => store.steps.basics?.values.ownerEmail,
  );

  return (
    <Stepper>
      <Stepper.Step id="basics">
        <Stepper.Title>Basics</Stepper.Title>
        <Stepper.Hint>Name and owner</Stepper.Hint>
        <Stepper.Content>
          <BasicsStep />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="escalation" disabled={!ownerEmail}>
        <Stepper.Title>Escalation</Stepper.Title>
        <Stepper.Hint>Unlocks with an owner email</Stepper.Hint>
        <Stepper.Content>
          <EscalationStep />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="notification">
        <Stepper.Title>Notification</Stepper.Title>
        <Stepper.Hint>Who gets notified</Stepper.Hint>
        <Stepper.Content>
          <NotificationStep />
        </Stepper.Content>
      </Stepper.Step>
    </Stepper>
  );
}
```

The example above is a plain click-through flow without validation. Its Escalation step is `disabled` until the user enters an owner email. The user cannot select a disabled step, and Next skips it. The sections below cover validation.

`createStepper` returns the `Stepper` component and the `useStepper` and `useStep` hooks. They all share one store of step values and statuses.

- Call `createStepper` at module level, not inside a render function. Inside a render function, every render would create a new store and lose the state.
- Render at most one mounted `Stepper` per `createStepper` call. Two would share the same state, and unmounting one would clear it for both.
- Use `useStepper` for the flow, such as the current step or `goToStep`.
- Use `useStep` for the values and the status of a single step.
