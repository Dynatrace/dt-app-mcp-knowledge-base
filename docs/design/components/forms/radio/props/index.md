Use the `Radio` to let users select one option from a small group of mutually exclusive choices. The choices are presented so users can compare all options at once.

**`RadioProps`**

```ts
export declare type RadioProps = Pick<FormControlProps<string, never, HTMLLabelElement>, 'disabled' | 'value' | 'onFocus' | 'onBlur'> & DOMProps & StylingProps & WithChildren & DataTestId & AriaLabelingProps & BehaviorTrackingProps & {
    onFocusChange?: (isFocused: boolean) => void;
};
```

**`RadioGroupProps`**

```ts
export declare type RadioGroupProps = FormControlProps<string | null, (value: string, event?: FocusEvent<HTMLInputElement>) => void | never, HTMLDivElement> & StylingProps & WithChildren & DataTestId & MaskingProps & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```
