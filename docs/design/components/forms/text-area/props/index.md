The `TextArea` component can be used as a multi-line plain-text editing control to enter free-form text, such as a comment on a form. The component uses a fallback FormFieldMessages context if it wasn't wrapped in a FormField.

**`TextAreaProps`**

```ts
export declare type TextAreaProps = FormControlProps<string | null, (value: string, event: ChangeEvent<HTMLTextAreaElement>) => void | never, HTMLDivElement> & StylingProps & DataTestId & MaskingProps & KeyboardEvents & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    onFocusChange?: (isFocused: boolean) => void;
    placeholder?: string;
    resize?: 'both' | 'vertical' | 'horizontal' | 'none';
    cols?: number;
    rows?: number;
    minLength?: number;
    maxLength?: number;
    autoComplete?: string;
    width?: 'content' | 'full' | Property.Width<string & Record<string, never>>;
};
```
