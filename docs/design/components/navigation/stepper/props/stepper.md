## Stepper

The `Stepper` renders the step list, the content of the current step, and the footer.

**`StepperProps`**

| Prop             | Type                                                                                                        | Default                           | Description                                                                                                                                                                                                                                                                                                                                           |
| ---------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `children`       | `ReactNode`                                                                                                 |                                   | One or more \`Stepper.Step\` elements with unique ids. Only \`Stepper.Step\` elements that are direct children are rendered. A step inside a Fragment or returned by a wrapper component is ignored. In development, the Stepper logs a warning for ignored elements and for duplicate ids.                                                           |
| `defaultStepId`  | `keyof T & string`                                                                                          | `first step in declaration order` | The step the wizard starts on.                                                                                                                                                                                                                                                                                                                        |
| `onStepSelected` | `(payload: StepperNavigationPayload<T>) => void`                                                            |                                   | Called after the user selects a step in the navigation and the step has changed. Never fires for Next, Back or \`goToStep()\`.                                                                                                                                                                                                                        |
| `onComplete`     | `(payload: StepperCompletePayload<T>) => (keyof T & string) \| void \| Promise<(keyof T & string) \| void>` |                                   | Called when the user presses Finish, whether or not a step is invalid. Return a step id to navigate there, or the current step id to handle it yourself. Returning \`undefined\` goes to the first invalid step, if any. Throw a \`StepperRefusal\` to stay on the step and mark it invalid. Any other error is reported and the step stays as it is. |

**`StepperNavigationPayload`**

| Prop                       | Type               | Default | Description                                                          |
| -------------------------- | ------------------ | ------- | -------------------------------------------------------------------- |
| `currentStepId` (required) | `keyof T & string` |         | The step the user is leaving.                                        |
| `nextStepId` (required)    | `keyof T & string` |         | The step the user is going to.                                       |
| `status`                   | `StepStatus`       |         | The departing step's status in the store. The key is always present. |
| `snapshot` (required)      | `T`                |         | Values of every step currently in the flow, keyed by step id.        |

**`StepperCompletePayload`**

| Prop                       | Type                           | Default | Description                                                                                                                              |
| -------------------------- | ------------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `currentStepId` (required) | `keyof T & string`             |         | The step the user completed from, always the last step in the flow.                                                                      |
| `invalidSteps` (required)  | `Array<StepperInvalidStep<T>>` |         | Every step in the flow with an invalid status, in navigation order. Empty when none. Required steps the user never visited are included. |
| `snapshot` (required)      | `T`                            |         | Values of every step currently in the flow, keyed by step id.                                                                            |

**`StepperInvalidStep`**

| Prop                  | Type               | Default | Description                                 |
| --------------------- | ------------------ | ------- | ------------------------------------------- |
| `id` (required)       | `keyof T & string` |         | The invalid step.                           |
| `required` (required) | `boolean`          |         | \`false\` when the step is marked optional. |

### Stepper.Step

Use `Stepper.Step` to declare one step. Inside it, use `Stepper.Title`, `Stepper.Description`, `Stepper.Hint`, `Stepper.ErrorMessage`, and `Stepper.Content` to fill the step. `Stepper.Hint` and `Stepper.ErrorMessage` share one line in the step list. The `Stepper` shows the error message only while the step is `invalid`.

**`StepperStepProps`**

| Prop            | Type                                                                           | Default | Description                                                                                                                                                                                                                                                                              |
| --------------- | ------------------------------------------------------------------------------ | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id` (required) | `TStepId`                                                                      |         | Stable identifier of the step, used as the store key. Must be unique within the Stepper.                                                                                                                                                                                                 |
| `children`      | `ReactNode`                                                                    |         | Step content. Typically \`Stepper.Title\`, \`Stepper.Description\`, \`Stepper.Hint\`, \`Stepper.ErrorMessage\` and \`Stepper.Content\`. Only these elements are read, and only when they are direct children. Elements inside a Fragment or returned by a wrapper component are ignored. |
| `onNext`        | `(payload: TNavigationPayload) => TStepId \| void \| Promise<TStepId \| void>` |         | Called when the user presses Next on this step. Return a step id to navigate there, or \`undefined\` to keep the default verdict. Throw a \`StepperRefusal\` to stay on the step and mark it invalid. Any other error is reported and the step stays as it is.                           |
| `onBack`        | `(payload: TNavigationPayload) => void`                                        |         | Called after the user pressed Back on this step and navigation completed.                                                                                                                                                                                                                |
| `required`      | `boolean`                                                                      | `true`  | Marks the step as required. An optional step never blocks Next.                                                                                                                                                                                                                          |
| `disabled`      | `boolean`                                                                      | `false` | Blocks navigating to the step.                                                                                                                                                                                                                                                           |

### Stepper.Control

Use `Stepper.Control` to connect a field to the values of the enclosing step. It renders no element of its own. It passes the field to a render function. Pass the `value` and `onChange` of the field to your input. The `value` is `null` while the store holds no value, so fall back to an empty string for inputs that need one.

**`StepperControlProps`**

| Prop                  | Type                                                                 | Default | Description                                                                          |
| --------------------- | -------------------------------------------------------------------- | ------- | ------------------------------------------------------------------------------------ |
| `step`                | `K`                                                                  |         | Narrows \`name\` and the value type. The field always belongs to the enclosing step. |
| `name` (required)     | `N`                                                                  |         | Identifies the field within its step.                                                |
| `children` (required) | `(field: StepperControlField<StepFieldValue<T, K, N>>) => ReactNode` |         | Render function that receives the field and returns the control.                     |

**`StepperControlField`**

| Prop                  | Type                 | Default | Description                                                              |
| --------------------- | -------------------- | ------- | ------------------------------------------------------------------------ |
| `name` (required)     | `string`             |         | The field name, without any step prefix.                                 |
| `value` (required)    | `V \| null`          |         | The current value in the store. \`null\` while the store holds no value. |
| `onChange` (required) | `(value: V) => void` |         | Writes a new value to the store.                                         |

### StepperRefusal

Throw a `StepperRefusal` from `onNext` or `onComplete` to keep the user on the current step. The `Stepper` marks the step as `invalid`. The optional message is added to the `errors` of the step status, after the errors your app already set and without duplicates. Any other thrown error is a failure and does not change the status.

```ts
throw new StepperRefusal('The username is taken.');
```
