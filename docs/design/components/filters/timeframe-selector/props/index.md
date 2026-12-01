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
