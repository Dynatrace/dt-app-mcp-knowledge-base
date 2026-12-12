Use `Tabs` to organize related content into distinct views that users navigate one at a time. Selecting a tab replaces the entire content area.

**`TabsProps`**

```ts
export declare type TabsProps = TabsBaseProps & (TabsControlledProps | TabsUncontrolledProps);
```

**`TabsBaseProps`**

| Prop                  | Type                     | Default | Description                                                                                                             |
| --------------------- | ------------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------- |
| `disabled`            | `boolean`                | `false` | Whether the whole tab group is disabled.                                                                                |
| `id`                  | `string`                 |         | The element's unique identifier. See [MDN]\(https\://developer.mozilla.org/en-US/docs/Web/HTML/Global_attributes/id). |
| `children` (required) | `ReactNode`              |         | The collection of tabs to display.                                                                                      |
| `panelOverflow`       | `'hidden' \| 'scroll-y'` |         | The overflow behavior of the tab panel.                                                                                 |

**`TabsControlledProps`**

| Prop                       | Type                              | Default | Description                                           |
| -------------------------- | --------------------------------- | ------- | ----------------------------------------------------- |
| `selectedIndex` (required) | `number`                          |         | The index of the selected tab.                        |
| `onChange` (required)      | `(selectedIndex: number) => void` |         | Handler that is called when the selected tab changes. |
| `defaultIndex`             | `never`                           |         | The default index of the selected tab.                |

**`TabsUncontrolledProps`**

| Prop            | Type     | Default | Description                                           |
| --------------- | -------- | ------- | ----------------------------------------------------- |
| `selectedIndex` | `never`  |         | The index of the selected tab.                        |
| `defaultIndex`  | `number` |         | The default index of the selected tab.                |
| `onChange`      | `never`  |         | Handler that is called when the selected tab changes. |

### Tab

Use the `Tab` component to specify the content and title for a single tab.

**`TabProps`**

| Prop                  | Type        | Default | Description                                                                                                           |
| --------------------- | ----------- | ------- | --------------------------------------------------------------------------------------------------------------------- |
| `children` (required) | `ReactNode` |         | Rendered contents of the option.                                                                                      |
| `disabled`            | `boolean`   | `false` | Whether the tab should be disabled. If true, the tab cannot be clicked and its tab panel does not render any content. |
| `title` (required)    | `string`    |         | The text shown on the tab. This must be unique.                                                                       |
| `prefixIcon`          | `ReactNode` |         | The prefix icon shown in front of the tab text.                                                                       |
| `keepMounted`         | `boolean`   | `false` | Defines if the tabs content will be kept in the DOM, even if the content is not shown to the user.                    |
