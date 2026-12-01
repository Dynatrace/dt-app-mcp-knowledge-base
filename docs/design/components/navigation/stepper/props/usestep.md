## useStep

`useStep` reads and writes the values and the status of one step. Call it with a step id, with a config object, or with no argument inside a `Stepper.Step`.

**`UseStepConfig`**

| Prop           | Type                        | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| -------------- | --------------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`           | `K`                         |         | The step to read and write. Defaults to the enclosing \`Stepper.Step\`. Pass it to access another step's data, also from outside a \`Stepper.Step\`.                                                                                                                                                                                                                                                                                                                                   |
| `initialState` | `Partial<StepValues<T, K>>` | `\{\}`  | The step's initial values. Read once, on the first render of the step. Later changes to this value are ignored, and \`resetStepData\` returns the step to the value from that first render. To fill in data that loads later, use \`setValues\` instead. It never overwrites a value already in the store. Fields it does not name start as \`null\`. Applies to the step named by \`id\`. If several \`useStep\` calls name the same step, pass \`initialState\` in only one of them. |

**`UseStepResult`**

| Prop                   | Type                                                                                                     | Default | Description                                   |
| ---------------------- | -------------------------------------------------------------------------------------------------------- | ------- | --------------------------------------------- |
| `id` (required)        | `K`                                                                                                      |         | The id of the step the hook reads and writes. |
| `values` (required)    | `StepValues<T, K>`                                                                                       |         | The step's values.                            |
| `status`               | `StepStatus`                                                                                             |         | The step's status.                            |
| `setValues` (required) | `(update: Partial<StepValues<T, K>> \| ((prev: StepValues<T, K>) => Partial<StepValues<T, K>>)) => void` |         | Shallow-merges into the step's values.        |
| `setStatus` (required) | `(status: StepStatus \| undefined) => void`                                                              |         | Writes the step's status.                     |
