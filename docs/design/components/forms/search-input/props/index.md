Use the `SearchInput` component for search queries. It includes a built-in `Clear` button for quick resets.

**`SearchInputProps`**

```ts
export declare type SearchInputProps = Pick<BaseInputProps, 'variant' | 'onBlur' | 'autoComplete' | 'placeholder' | 'minLength' | 'maxLength'> & FormControlStateProps & WithChildren & StylingProps & DataTestId & MaskingProps & FormControlProps<string | null, (value: string) => void, HTMLInputElement> & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```
