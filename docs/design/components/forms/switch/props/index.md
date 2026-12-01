Use the `Switch` to let users toggle a setting between on and off. The change takes effect immediately without requiring a separate confirmation step.

**`SwitchProps`**

```ts
export declare type SwitchProps = FormControlProps<boolean | null, (checked: boolean, event?: ChangeEvent<HTMLInputElement>) => void | never, HTMLDivElement> & StylingProps & DataTestId & MaskingProps & BehaviorTrackingProps & WithChildren & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    formValue?: string;
};
```
