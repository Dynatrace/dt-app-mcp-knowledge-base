Use the `TextInput` component to request a small amount of information, such as a name or an email address. To let users input larger amounts of text, use a `TextArea` instead.

**`TextInputProps`**

```ts
export declare type TextInputProps = Pick<BaseInputProps, 'autoComplete' | 'placeholder' | 'variant' | 'minLength' | 'maxLength' | 'pattern' | 'onClick' | 'onKeyDown' | 'onKeyUp' | 'onFocus' | 'onBlur' | 'onValidityChange' | 'role' | 'className' | 'style' | 'data-testid' | 'data-dtrum-mask' | 'data-dtrum-allow'> & FormControlProps<string | null, (value: string, event: ChangeEvent<HTMLInputElement>) => void, HTMLInputElement> & WithChildren & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    type?: 'text' | 'password' | 'email' | 'url' | 'tel' | 'search';
};
```

**`TextInputUncontrolledProps`**

| Prop           | Type     | Default | Description                     |
| -------------- | -------- | ------- | ------------------------------- |
| `defaultValue` | `string` |         | The default value of the input. |
| `value`        | `never`  |         | The value of the input.         |

**`TextInputControlledProps`**

| Prop           | Type     | Default | Description                     |
| -------------- | -------- | ------- | ------------------------------- |
| `defaultValue` | `never`  |         | The default value of the input. |
| `value`        | `string` |         | The value of the input.         |

### TextInput.Prefix, TextInput.Suffix

You can use the `TextInput.Prefix` component to render custom content in front of the input, or the `TextInput.Suffix` component if you need to render content after it.

### TextInput.Button

You can use the `TextInput.Button` component to render a button inside the `TextInput.Prefix` or `TextInput.Suffix` component.
