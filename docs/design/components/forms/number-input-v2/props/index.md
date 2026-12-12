Use `NumberInputV2` to let users enter integers and floating-point numbers.

**`NumberInputV2Props`**

```ts
export declare type NumberInputV2Props = Pick<BaseInputProps, 'placeholder' | 'variant' | 'onKeyUp' | 'onKeyDown' | 'className' | 'style' | 'data-testid' | 'data-dtrum-mask' | 'data-dtrum-allow'> & FormControlProps<number | null, (value: number | null) => void> & PropsWithChildren & FocusEvents & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    min?: number;
    max?: number;
    step?: number;
    stepMultiplier?: number;
};
```

### NumberInput.Prefix, NumberInput.Suffix

You can use the `NumberInput.Prefix` component to render custom content in front of the input, or the `NumberInput.Suffix` component if you need to render content after it.

**`BaseInputContentProps`**

| Prop                  | Type        | Default | Description                                  |
| --------------------- | ----------- | ------- | -------------------------------------------- |
| `children` (required) | `ReactNode` |         | Elements to be displayed in the Prefix slot. |

### NumberInput.Button

You can use the `NumberInput.Button` component to render a button inside the `NumberInput.Prefix` or `NumberInput.Suffix` component.

**`BaseInputButtonProps`**

| Prop                             | Type                    | Default | Description                                                                                                                                                                                                                                                                                                                                                                                                                      |
| -------------------------------- | ----------------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `children` (required)            | `ReactNode`             |         | Elements to be displayed in the BaseInput Button slot, preferably an icon or a similar visual element                                                                                                                                                                                                                                                                                                                            |
| `disabled`                       | `boolean`               | `false` | If a button is disabled e.g. it cannot be interacted with. By default, it inherits the disabled prop of the BaseInput, but can be overwritten.                                                                                                                                                                                                                                                                                   |
| `tooltipText`                    | `string`                |         | If specified, a tooltip is rendered with this text, which describes what the button does. The text is also used as \`aria-label\` while the tooltip is closed, ensuring a valid accessible name at all times. Please also consider translating the text in an internationalized context and use a short text description for the tooltip. The positioning and placing of the according tooltip will be handled by the component. |
| `tooltipBehavioralTrackingProps` | `BehaviorTrackingProps` |         | Behavioral tracking props to forward exclusively to the tooltip overlay. These will not be applied to the button itself.                                                                                                                                                                                                                                                                                                         |
| `onClick`                        | `MouseEventHandler`     |         | Called when the button is interacted with.                                                                                                                                                                                                                                                                                                                                                                                       |
| `readOnly`                       | `boolean`               |         | Determines whether the input is in read-only mode.                                                                                                                                                                                                                                                                                                                                                                               |
