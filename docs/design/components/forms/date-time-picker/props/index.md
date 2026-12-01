Component to comfortably enter a date time value. The `DateTimePicker` component automatically uses the user's settings for the locale and timezone and formats the date and time accordingly.

**`DateTimePickerProps`**

```ts
export declare type DateTimePickerProps = FormControlProps<TimeValue | string | null, (value: TimeValue | string | null) => void, HTMLDivElement> & StylingProps & DataTestId & MaskingProps & DateTimePickerTypeProps & BehaviorTrackingProps & {
    min?: string;
    max?: string;
    placeholder?: string;
    _form?: string;
    _messageTarget?: _MessageTarget | _MessageTarget[];
};
```
