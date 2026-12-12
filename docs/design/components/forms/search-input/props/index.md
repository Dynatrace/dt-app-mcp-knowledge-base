Use the `SearchInput` component for search queries. It includes a built-in `Clear` button for quick resets.

**`SearchInputProps`**

```ts
export declare type SearchInputProps = Pick<BaseInputProps, 'variant' | 'onBlur' | 'autoComplete' | 'placeholder' | 'minLength' | 'maxLength'> & FormControlStateProps & WithChildren & StylingProps & DataTestId & MaskingProps & FormControlProps<string | null, (value: string) => void, HTMLInputElement> & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```

### SearchInput.Suffix

Use the `SearchInput.Suffix` component to render content after the input.

### SearchInput.Button

Use the `SearchInput.Button` component to render a button inside the `SearchInput.Suffix` component.

### SearchInput.Stepper

Use the `SearchInput.Stepper` component to display match navigation controls inside the `SearchInput`.

**`SearchInputStepperProps`**

| Prop                         | Type                      | Default | Description                                        |
| ---------------------------- | ------------------------- | ------- | -------------------------------------------------- |
| `current` (required)         | `number`                  |         | The zero-based index of the current match.         |
| `onCurrentChange` (required) | `(value: number) => void` |         | Called when the current match index should change. |
| `total` (required)           | `number`                  |         | The total number of matches.                       |
