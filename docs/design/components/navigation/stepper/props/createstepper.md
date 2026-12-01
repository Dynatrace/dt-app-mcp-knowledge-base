## createStepper

`createStepper` returns the `Stepper` component, the `useStepper` hook, and the `useStep` hook, all bound to one store. Pass the step values as a type parameter to type step ids and fields.

**`CreateStepperOptions`**

| Prop      | Type      | Default | Description                                                                                                                |
| --------- | --------- | ------- | -------------------------------------------------------------------------------------------------------------------------- |
| `persist` | `boolean` | `false` | Keeps the store when the \`Stepper\` unmounts. The app then calls \`resetStepData()\` to clear values and statuses itself. |
