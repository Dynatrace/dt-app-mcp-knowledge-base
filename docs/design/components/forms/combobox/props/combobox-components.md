## Combobox components

### Combobox.Content

`Combobox.Content` wraps all options and groups. It's required.

**`ComboboxContentProps`**

```ts
export declare type ComboboxContentProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps & {
    loading?: boolean;
};
```

### Combobox.Option

Every option of the `Combobox` is represented by the children of `Combobox.Option`.

**`ComboboxOptionProps`**

```ts
export declare type ComboboxOptionProps = PropsWithChildren & StylingProps & DataTestId & BehaviorTrackingProps & {
    value: string;
    textValue?: string;
    id?: Key;
    'aria-label'?: string;
    disabled?: boolean;
};
```

### Combobox.Group

Use `Combobox.Group` to organize options into groups.

**`ComboboxGroupProps`**

```ts
export declare type ComboboxGroupProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps;
```

### Combobox.GroupLabel

Add a `Combobox.GroupLabel` inside each `Combobox.Group` to name the group.

**`ComboboxGroupLabelProps`**

```ts
export declare type ComboboxGroupLabelProps = PropsWithChildren<unknown> & StylingProps & DataTestId & BehaviorTrackingProps;
```

### Combobox.Prefix

`Combobox.Prefix` can only be used inside `Combobox.Option`.

**`ComboboxPrefixProps`**

```ts
export declare type ComboboxPrefixProps = PropsWithChildren & StylingProps & DataTestId & BehaviorTrackingProps;
```

### Combobox.Suffix

`Combobox.Suffix` can only be used inside `Combobox.Option`.

**`ComboboxSuffixProps`**

```ts
export declare type ComboboxSuffixProps = PropsWithChildren & StylingProps & DataTestId & BehaviorTrackingProps;
```
