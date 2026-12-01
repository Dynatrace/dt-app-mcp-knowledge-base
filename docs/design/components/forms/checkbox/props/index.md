Use the `Checkbox` to let users select one or more options from a list, or to confirm a selection that requires a further action such as clicking a submit button.

**`CheckboxProps`**

```ts
export declare type CheckboxProps = FormControlProps<boolean | 'indeterminate' | null, (checked: boolean, event?: ChangeEvent<HTMLInputElement>) => void | never, HTMLDivElement> & StylingProps & DataTestId & WithChildren & MaskingProps & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    onFocusChange?: (isFocused: boolean) => void;
    formValue?: string;
};
```
