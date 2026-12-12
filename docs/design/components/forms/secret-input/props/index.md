Use the `SecretInput` to let users enter write-only secrets, such as API tokens. After a secret is stored, the input shows a fixed mask with a "Replace" button, so the secret can be changed but never displayed again.

**`SecretInputProps`**

```ts
export declare type SecretInputProps = Pick<BaseInputProps, 'placeholder' | 'autoComplete' | 'minLength' | 'maxLength' | 'pattern' | 'onKeyDown' | 'onKeyUp' | 'className' | 'style' | 'data-testid' | 'data-dtrum-allow' | 'onFocus' | 'onBlur'> & FormControlProps<string | null, (value: string) => void> & BehaviorTrackingProps & {
    'data-dtrum-mask'?: boolean;
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```
