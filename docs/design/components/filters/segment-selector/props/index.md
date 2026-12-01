Use the `SegmentSelector` as a top-level filter to narrow data by segment, setting the scope for any additional filters applied alongside it.

**`SegmentSelectorProps`**

```ts
export declare type SegmentSelectorProps = DOMProps & WithChildren & StylingProps & DataTestId & MaskingProps & BehaviorTrackingProps & Omit<FormControlBaseProps<(...args: any[]) => void, HTMLButtonElement>, 'onChange' | 'controlState' | 'validationMode'> & {
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
    validationMode?: ValidationMode;
    variant?: 'default' | 'compact';
    onOpenChange?: (isOpen: boolean) => void;
};
```
