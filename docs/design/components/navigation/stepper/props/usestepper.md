## useStepper

`useStepper` returns the store, or the part of it that your selector picks. It works inside and outside the `Stepper`.

**`StepperStore`**

| Prop                       | Type                                                                                                                                | Default | Description                                                                                                                                                                                                                                                                                                                 |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `currentStepId` (required) | `keyof T & string`                                                                                                                  |         | The id of the active step.                                                                                                                                                                                                                                                                                                  |
| `stepIds` (required)       | `Array<keyof T & string>`                                                                                                           |         | Ids of the steps currently in the flow, in navigation order.                                                                                                                                                                                                                                                                |
| `isValid` (required)       | `boolean`                                                                                                                           |         | \`true\` when no step in the flow has \`status.validity === 'invalid'\`.                                                                                                                                                                                                                                                    |
| `steps` (required)         | `{ [K in keyof T]: StepData<T[K]>; }`                                                                                               |         | Per-step state, keyed by step id. Also holds steps that left the flow.                                                                                                                                                                                                                                                      |
| `goToStep` (required)      | `(stepId: keyof T & string) => void`                                                                                                |         | Navigates to a step. Bypasses reachability, does not validate and does not fire \`onStepSelected\`.                                                                                                                                                                                                                         |
| `setStepData` (required)   | `<K extends keyof T & string>(stepId: K, update: StepDataUpdate<T[K]> \| ((prev: StepData<T[K]>) => StepDataUpdate<T[K]>)) => void` |         | Updates \`status\`, \`values\` or both for a step. \`values\` is shallow-merged.                                                                                                                                                                                                                                            |
| `resetStepData` (required) | `(stepId?: keyof T & string) => void`                                                                                               |         | Returns one step, or every step in the flow when \`stepId\` is omitted, to its \`initialState\` and clears the \`status\`. Fields missing from \`initialState\` return to \`null\`. A step without \`initialState\` keeps its values. Does not navigate. Call it yourself when the store is created with \`persist: true\`. |

**`StepData`**

| Prop                | Type         | Default | Description                                               |
| ------------------- | ------------ | ------- | --------------------------------------------------------- |
| `status`            | `StepStatus` |         | Validation status of the step. \`undefined\` while unset. |
| `values` (required) | `TValues`    |         | Values of the step.                                       |

**`StepDataUpdate`**

| Prop     | Type               | Default | Description                                                                                          |
| -------- | ------------------ | ------- | ---------------------------------------------------------------------------------------------------- |
| `status` | `StepStatus`       |         | Replaces the step's status. Pass \`undefined\` to clear it. Omit the key to keep the current status. |
| `values` | `Partial<TValues>` |         | Values to shallow-merge into the step's values.                                                      |

**`StepStatus`**

| Prop                  | Type                | Default | Description                              |
| --------------------- | ------------------- | ------- | ---------------------------------------- |
| `validity` (required) | `Validity`          |         | Validity of the step.                    |
| `errors` (required)   | `ValidationError[]` |         | Errors that currently apply to the step. |
