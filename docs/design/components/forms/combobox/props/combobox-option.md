### Combobox.Option

Every option of the `Combobox` is represented by the children of `Combobox.Option`.

**`ComboboxOptionProps`**

```ts
export declare type ComboboxOptionProps = PropsWithChildren & StylingProps & DataTestId & BehaviorTrackingProps & {
    value: string;
    textValue?: string;
    id?: Key;
    'aria-label'?: string;
    disabled?: boolean;
};
```
