## StepperNavigation

Use `StepperNavigation`, `StepperPanel`, and `StepperFooter` to build your own multistep flow without `createStepper`. They render from the props you pass and report user actions through callbacks. You own the current step, the validation, and what happens on Next or Finish.

`StepperNavigation` shows the steps as a list. It switches between a vertical list and a compact horizontal bar, depending on the available width, and supports keyboard navigation. It calls `onNavigate` when the user selects a step. It does not decide whether the user may go there, so check that in your handler. Only a `disabled` step cannot be selected.

**`StepperNavigationProps`**

| Prop                       | Type                                   | Default  | Description                                                                                                                                                                                                                                                                                                                                               |
| -------------------------- | -------------------------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `steps` (required)         | `StepDetails[]`                        |          | The steps to display, in order. Each step needs a unique \`id\`.                                                                                                                                                                                                                                                                                          |
| `currentStepId` (required) | `string`                               |          | Identifier of the currently selected step. If no step matches, none is marked as current and the first step is the one reached with Tab.                                                                                                                                                                                                                  |
| `orientation`              | `'auto' \| 'vertical' \| 'horizontal'` | `'auto'` | Controls the navigation layout. \`'auto'\` adapts to the container width. ArrowUp and ArrowLeft move to the previous step, ArrowDown and ArrowRight to the next, in every layout. Outside a Stepper, \`'auto'\` and \`'horizontal'\` measure a wrapper that fills the parent, so the parent needs a definite width (a shrink-to-fit parent collapses it). |
| `onNavigate`               | `(stepId: string) => void`             |          | Callback fired with the step's id when the user selects a step. It also fires when the selected step is the current one, and never fires for disabled steps.                                                                                                                                                                                              |

**`StepDetails`**

| Prop            | Type        | Default | Description                                                                                                                                                                        |
| --------------- | ----------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id` (required) | `string`    |         | Unique identifier of the step.                                                                                                                                                     |
| `title`         | `ReactNode` |         | Step title. A tooltip shows the full title when it is truncated.                                                                                                                   |
| `hint`          | `ReactNode` |         | Secondary text shown below the title. A tooltip shows the full text when it is truncated.                                                                                          |
| `errorMessage`  | `ReactNode` |         | Message shown instead of the hint when \`validity\` is \`'invalid'\`. Without a message, the hint stays visible.                                                                   |
| `required`      | `boolean`   | `false` | Marks the step as required. Steps that are not required are labelled "Optional" in the navigation entry.                                                                           |
| `disabled`      | `boolean`   | `false` | Marks the step as disabled. The step stays focusable and is announced as disabled to assistive technology, but selecting it does nothing.                                          |
| `validity`      | `Validity`  |         | Validation state shown on the step indicator. Without a value, or while \`'pending'\` or \`'aborted'\`, the step shows the neutral look of a step that has not been validated yet. |

**`Validity`**

```ts
export declare type Validity = 'pending' | 'valid' | 'invalid' | 'aborted';
```
