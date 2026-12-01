:::caution Deprecated

This component is deprecated and will be removed in a future release. Please use the NumberInputV2 component instead.

:::

Number inputs let users enter and edit integers and floating-point numbers.

**`NumberInputProps`**

```ts
export declare type NumberInputProps = Pick<BaseInputProps, 'autoComplete' | 'placeholder' | 'minLength' | 'maxLength' | 'pattern' | 'onKeyUp' | 'className' | 'style' | 'data-testid' | 'data-dtrum-mask' | 'data-dtrum-allow'> & Omit<FormControlProps<number | null, (value: number | null) => void>, 'validationMode'> & FocusEvents & BehaviorTrackingProps & {
    onKeyDown?: KeyboardEventHandler<HTMLInputElement>;
    min?: number | string;
    max?: number | string;
    step?: number;
};
```
