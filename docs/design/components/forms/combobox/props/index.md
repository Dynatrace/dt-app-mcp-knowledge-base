The `Combobox` component allows users to choose one option from a collapsed dropdown, filter options by typing, or create a new one.

**`ComboboxProps`**

```ts
export declare type ComboboxProps = PropsWithChildren<Omit<FormControlProps<string | null, (value: string | null) => void, HTMLInputElement>, 'controlState' | 'validationMode'>> & DOMProps & StylingProps & DataTestId & BehaviorTrackingProps & MaskingProps & {
    onCreateOption?: (inputValue: string) => void;
    onOpenChange?: (isOpen: boolean) => void;
    placeholder?: string;
    createLabel?: string;
};
```

## Combobox components
