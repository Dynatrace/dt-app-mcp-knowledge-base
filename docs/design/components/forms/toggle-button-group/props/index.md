`ToggleButtonGroup` lets users toggle between a set of related options, typically with one preselected. It's best for switching between views or a compact group of options with immediate effect.

**`ToggleButtonGroupProps`**

```ts
export declare type ToggleButtonGroupProps = FormControlProps<string | null, (value: string, event?: SyntheticEvent<HTMLElement | SVGElement>) => void | never, HTMLDivElement> & PropsWithChildren & DOMProps & StylingProps & DataTestId & MaskingProps & BehaviorTrackingProps & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    width?: 'content' | 'full' | CSS.Property.Width<string & {}>;
};
```
