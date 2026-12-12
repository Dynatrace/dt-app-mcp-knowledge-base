The `SpaceSelector` allows you to select a single space.

**`SpaceSelectorProps`**

```ts
export declare type SpaceSelectorProps = FormControlProps<SelectSingleValue<SpaceSelectorOption>, (value: SelectSingleValue<SpaceSelectorOption>) => void, HTMLElement> & MaskingProps & StylingProps & {
    options: SpaceSelectorOption[];
    width?: SelectTriggerWidthOptionsType;
};
```

**`SpaceSelectorOption`**

| Prop              | Type     | Default | Description                                                   |
| ----------------- | -------- | ------- | ------------------------------------------------------------- |
| `id` (required)   | `string` |         | Unique identifier of the space.                               |
| `name` (required) | `string` |         | Name shown for the space in the trigger and the options list. |
