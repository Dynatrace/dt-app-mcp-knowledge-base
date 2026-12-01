## Item

The `ToggleButtonGroup.Item` component is used to render individual elements within the `ToggleButtonGroup`.

**`ToggleButtonGroupItemProps`**

```ts
export declare type ToggleButtonGroupItemProps = Omit<FormControlProps<string, never>, 'validationMode'> & PropsWithChildren & DOMProps & AriaLabelingProps & StylingProps & DataTestId & BehaviorTrackingProps & {
    tooltip?: string;
    checked?: boolean;
    hovered?: boolean;
};
```
