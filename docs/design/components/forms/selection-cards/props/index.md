`SelectionCards` presents a set of options as selectable cards. Wrap the `SelectionCard` items inside it.

**`SelectionCardsProps`**

```ts
export declare type SelectionCardsProps = (FormControlProps<string | null, (value: string) => void, HTMLDivElement> extends infer TProps ? TProps extends unknown ? Omit<TProps, 'controlState' | 'name' | 'required'> : never : never) & StylingProps & DataTestId & BehaviorTrackingProps & MaskingProps & WithChildren & {
    layout?: 'grid' | 'list';
    maxColumns?: 1 | 2 | 3 | 4;
    type?: 'radio';
    required?: boolean;
    name?: string;
};
```
