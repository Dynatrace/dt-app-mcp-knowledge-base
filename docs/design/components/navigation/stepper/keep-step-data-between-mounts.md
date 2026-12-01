## Keep step data between mounts

By default, the `Stepper` clears its step data when it unmounts. That fits a flow that starts fresh every time, such as a creation wizard in a dialog.

Pass `persist: true` to `createStepper` when the user can leave and come back to the same data, for example when the `Stepper` is on a page the user can navigate away from. The `Stepper` then keeps values, statuses, and the current step when it unmounts, so the user returns to where they left off.

You are now responsible for clearing the data. Call `resetStepData` from `useStepper` when the data is no longer needed, for example after the flow finishes. It returns every step to its `initialState` and clears the statuses. Pass a step id to reset only that step. `resetStepData` does not navigate, so the user stays on the current step.

Hide and show the `Stepper` in the example. The alert name stays until you press Reset step data.

**Persist**

```tsx
import { useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import {
  FormField,
  FormFieldMessages,
  Label,
  TextInput,
} from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';
import { createStepper } from '@dynatrace/strato-components/navigation';

type Steps = {
  basics: { name: string };
  review: Record<string, never>;
};

// highlight-next-line
const { Stepper, useStepper, useStep } = createStepper<Steps>({
  persist: true,
});

function Persist() {
  const [visible, setVisible] = useState(true);
  const resetStepData = useStepper((store) => store.resetStepData);
  useStep({ id: 'basics', initialState: { name: '' } });

  return (
    <Flex flexDirection="column" gap={16}>
      <Flex gap={8}>
        <Button onClick={() => setVisible((current) => !current)}>
          {visible ? 'Hide Stepper' : 'Show Stepper'}
        </Button>
        {/* highlight-start */}
        <Button onClick={() => resetStepData()}>Reset step data</Button>
        {/* highlight-end */}
      </Flex>
      {visible && (
        <Stepper>
          <Stepper.Step id="basics">
            <Stepper.Title>Basics</Stepper.Title>
            <Stepper.Content>
              <FormField>
                <Label>Alert name</Label>
                <Stepper.Control name="name">
                  {(field) => (
                    <TextInput
                      value={field.value ?? ''}
                      onChange={field.onChange}
                    />
                  )}
                </Stepper.Control>
                <FormFieldMessages />
              </FormField>
            </Stepper.Content>
          </Stepper.Step>
          <Stepper.Step id="review">
            <Stepper.Title>Review</Stepper.Title>
            <Stepper.Content>
              Hide and show the Stepper. The alert name stays until you reset.
            </Stepper.Content>
          </Stepper.Step>
        </Stepper>
      )}
    </Flex>
  );
}
```
