## Select base components

### Select.Content

The `Select.Content` wraps all the custom content of the overlay, including the options, groups, and group labels.

**`SelectContentProps`**

```ts
export declare type SelectContentProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps & {
    loading?: boolean;
    width?: SelectContentWidthOptionsType;
    showSelectedOptionsFirst?: boolean;
};
```

### Select.Prefix

The `Select.Prefix` component can only be used inside the `Select.DisplayValue` component or the `Select.Option` component.

**`SelectPrefixProps`**

```ts
export declare type SelectPrefixProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps;
```

### Select.Suffix

The `Select.Suffix` component can only be used inside the `Select.Option` component.

**`SelectSuffixProps`**

```ts
export declare type SelectSuffixProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps;
```
