## IntentButton components

### IntentButton.Item

Has the same properties as the `IntentButton` component and can also use the `IntentButton.Icon` component.

**`IntentButtonProps`**

```ts
export declare type IntentButtonProps = Exclude<IntentProps, 'onSelect' | 'icon'> & Pick<ButtonOwnProps, 'onClick' | 'color' | 'variant' | 'width' | 'aria-disabled' | 'textAlign' | 'size' | 'disabled'> & BehaviorTrackingProps & {
    showMenu?: boolean;
};
```

### IntentButton.Icon

Use it to render an icon inside the `IntentButton` component or the `IntentButton.Item` component.

### IntentButton.OpenWith

The `OpenWith` component renders an `IntentMenu` with a default label that can't be changed. Pass the `payload` prop for the intent.

**`OpenWithProps`**

```ts
export declare type OpenWithProps = Omit<MenuIntentProps, 'onResponse' | 'options' | 'children'> & BehaviorTrackingProps;
```
