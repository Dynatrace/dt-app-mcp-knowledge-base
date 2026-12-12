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

### useSegments

**`useSegments`**

```ts
export declare const useSegments: () => {
    segments: FilterSegment[];
    addSegment: (segment: FilterSegment) => Promise<false | undefined>;
    removeSegment: (id?: string | null) => void;
    removeAllSegments: () => void;
    setSegments: (segments: FilterSegment[], force?: boolean) => Promise<void>;
};
```

### SegmentApplicabilityProvider

**`SegmentsRequirements`**

| Prop       | Type                   | Default | Description                                                                                                                                    |
| ---------- | ---------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `requires` | `RequiredDataObject[]` |         | Data sources and entity types the host view operates on. The Segment Selector warns when a selected segment does not cover all declared needs. |

### SegmentSelector.CustomTrigger

**`SegmentSelectorCustomTriggerProps`**

```ts
export declare type SegmentSelectorCustomTriggerProps = StylingProps & DataTestId & BehaviorTrackingProps & {
    children: ReactNode | ((customTriggerProps: {
        displayValue: ReactNode;
        isLoading: boolean;
    }, props: (StylingProps & DataTestId & (Partial<_ButtonAria<AnchorHTMLAttributes<HTMLButtonElement>>> & _AriaButtonProps)) | null) => ReactElement);
};
```
