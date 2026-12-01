The `Select` component allows you to choose one or multiple options from a collapsed dropdown with options.

**`SelectFormsProps`**

```ts
export declare type SelectFormsProps<OptionValue, Multiple extends boolean> = SelectBaseProps<OptionValue, Multiple> & FormControlProps<(Multiple extends true ? SelectMultiValue<OptionValue> : SelectSingleValue<OptionValue>) | null, (value: SelectOnChangeValue<OptionValue, Multiple>) => void, HTMLElement> & FormControlStateProps & DOMProps & StylingProps & DataTestId & BehaviorTrackingProps;
```

**`SelectBaseProps`**

```ts
export declare type SelectBaseProps<T, Multiple extends boolean> = PropsWithChildren<{
    compareBy?: keyof T | ((valueA: T, valueB: T) => boolean);
    name?: string;
    form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    required?: boolean;
    disabled?: boolean;
    onOpenChange?: (isOpen: boolean) => void;
    multiple?: Multiple;
    clearable?: boolean;
}> & MaskingProps;
```
