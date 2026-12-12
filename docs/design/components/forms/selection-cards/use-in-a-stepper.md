## Use in a Stepper

`SelectionCards` can serve as the input of a [Stepper](https://developer.dynatrace.com/design/components/navigation/Stepper.md) step. Wrap it in `Stepper.Control` and pass the field's name, value, and onChange to it. To keep users from moving on without a selection, throw a StepperRefusal in the step's `onNext` while nothing is selected.

**InStepper**

```tsx
import {
  FormField,
  FormFieldMessages,
  Label,
  SelectionCard,
  SelectionCards,
} from '@dynatrace/strato-components/forms';
import {
  createStepper,
  StepperRefusal,
} from '@dynatrace/strato-components/navigation';
import { Text } from '@dynatrace/strato-components/typography';

type Steps = {
  scope: { scope: string | null };
  review: Record<string, never>;
};

const { Stepper, useStep } = createStepper<Steps>();

function ScopeField() {
  const { status, setStatus } = useStep({
    id: 'scope',
    initialState: { scope: null },
  });

  return (
    <FormField>
      <Label>Monitoring scope</Label>
      <Stepper.Control name="scope">
        {(field) => (
          <SelectionCards
            name={field.name}
            value={field.value}
            onChange={(value) => {
              field.onChange(value);
              // The Stepper keeps the refusal until the app writes a new
              // status, so clear it as soon as the user selects an item.
              if (status?.validity === 'invalid') {
                setStatus({ validity: 'valid', errors: [] });
              }
            }}
          >
            <SelectionCard
              value="hosts"
              heading="Hosts"
              description="Monitor servers and virtual machines."
            />
            <SelectionCard
              value="containers"
              heading="Containers"
              description="Monitor pods and their workloads."
            />
            <SelectionCard
              value="databases"
              heading="Databases"
              description="Monitor queries and connections."
            />
          </SelectionCards>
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
      </FormFieldMessages>
    </FormField>
  );
}

function ScopeReview() {
  const { values } = useStep({ id: 'scope' });

  return <Text>Selected scope: {values.scope ?? 'none'}</Text>;
}

function InStepper() {
  return (
    <Stepper>
      <Stepper.Step
        id="scope"
        onNext={({ snapshot }) => {
          if (!snapshot.scope.scope) {
            // highlight-next-line
            throw new StepperRefusal('Select a monitoring scope.');
          }
        }}
      >
        <Stepper.Title>Scope</Stepper.Title>
        <Stepper.Hint>What to monitor</Stepper.Hint>
        <Stepper.ErrorMessage>Select a scope</Stepper.ErrorMessage>
        <Stepper.Content>
          <ScopeField />
        </Stepper.Content>
      </Stepper.Step>
      <Stepper.Step id="review">
        <Stepper.Title>Review</Stepper.Title>
        <Stepper.Content>
          <ScopeReview />
        </Stepper.Content>
      </Stepper.Step>
    </Stepper>
  );
}
```
