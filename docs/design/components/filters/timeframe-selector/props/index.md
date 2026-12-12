Use the `TimeframeSelector` to let users filter data by time, choosing from preset timeframes or entering a custom start and end time.

**`TimeframeSelectorProps`**

```ts
export declare type TimeframeSelectorProps = FormControlProps<RequireAtLeastOne<{
    from: string;
    to: string;
}> | RequireAtLeastOne<Timeframe> | null, (value: Timeframe | null) => void, HTMLDivElement> & StylingProps & DataTestId & PropsWithChildren & MaskingProps & BehaviorTrackingProps & {
    clearable?: boolean;
    min?: string;
    max?: string;
    precision?: 'minutes' | 'seconds' | 'milliseconds';
    stepper?: boolean;
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```

### TimeframeSelector presets components

#### TimeframeSelector.Presets

The `TimeframeSelector.Presets` component is used to render the list of preset items shown in the overlay.

**`TimeframeSelectorPresetsProps`**

| Prop       | Type        | Default | Description                                                                                        |
| ---------- | ----------- | ------- | -------------------------------------------------------------------------------------------------- |
| `children` | `ReactNode` |         | Children shown inside the presets list. A default list of presets is shown if no children are set. |

#### TimeframeSelector.PresetItem

The `TimeframeSelector.PresetItem` component is used to render a preset item to the list of presets shown in the overlay. This needs to be used inside the `TimeframeSelector.Presets` component.

**`TimeframeSelectorPresetItemProps`**

| Prop               | Type                            | Default | Description                        |
| ------------------ | ------------------------------- | ------- | ---------------------------------- |
| `value` (required) | `{ from: string; to: string; }` |         | The value of the timeframe preset. |

### TimeframeSelector trigger components

#### TimeframeSelector.Trigger

The `TimeframeSelector.Trigger` component is used to render the trigger that opens or closes the overlay.

**`TimeframeSelectorTriggerProps`**

```ts
export declare type TimeframeSelectorTriggerProps = PropsWithChildren & StylingProps & DataTestId & AriaLabelingProps & BehaviorTrackingProps & {
    placeholder?: ReactNode;
};
```

#### TimeframeSelector.DisplayValue

**`TimeframeSelectorDisplayValueProps`**

```ts
export declare type TimeframeSelectorDisplayValueProps = BehaviorTrackingProps & {
    children?: ReactNode | ((customTriggerProps: {
        displayValue: ReactNode;
    }) => ReactElement);
};
```

#### TimeframeSelector.CustomTrigger

**`TimeframeSelectorCustomTriggerProps`**

```ts
export declare type TimeframeSelectorCustomTriggerProps = AriaLabelingProps & StylingProps & DataTestId & BehaviorTrackingProps & {
    children: ReactNode | undefined | ((customTriggerProps: {
        displayValue: ReactNode;
        isInvalid: boolean;
        hint: string;
    }, props: (AriaLabelingProps & StylingProps & DataTestId & (Partial<_ButtonAria<AnchorHTMLAttributes<HTMLButtonElement>>> & _AriaButtonProps)) | null) => ReactElement);
};
```
