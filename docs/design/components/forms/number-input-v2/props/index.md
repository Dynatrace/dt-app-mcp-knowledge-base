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
