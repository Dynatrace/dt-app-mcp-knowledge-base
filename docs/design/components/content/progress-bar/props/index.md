Use the `ProgressBar` to indicate an ongoing saving or uploading process in a specific part of the page.

**`ProgressBarProps`**

| Prop               | Type                                                             | Default                                    | Description                                                                                                                                                                                                                                                                                                                        |
| ------------------ | ---------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value`            | `number \| 'indeterminate'`                                      | `'indeterminate'`                          | The current value.                                                                                                                                                                                                                                                                                                                 |
| `min`              | `number`                                                         | `0`                                        | The minimum allowed value.                                                                                                                                                                                                                                                                                                         |
| `max`              | `number`                                                         | `100`                                      | The maximum allowed value.                                                                                                                                                                                                                                                                                                         |
| `density`          | `'default' \| 'condensed'`                                       | `'default'`                                | Controls the density of the rendering.                                                                                                                                                                                                                                                                                             |
| `color`            | `'neutral' \| 'primary' \| 'success' \| 'warning' \| 'critical'` | `'primary' or a container's color.`        | Controls the color of the progress.                                                                                                                                                                                                                                                                                                |
| `'aria-valuetext'` | `string`                                                         | `the value of the progress as percentage.` | The aria-valuetext attribute defines the human-readable text alternative of aria-valuenow for a range widget. By default, the value will be given as a percentage. If the value is not a percentage, you should provide aria-valuetext. https\://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-valuetext |

### ProgressBar.Label

The label can be used to render any JSX above the `ProgressBar`. If you only use text inside the label, it will automatically apply a text-ellipsis when using the `ProgressBar` in condensed mode.

### ProgressBar.Icon

The icon is rendered at the top right of the `ProgressBar`. It's recommended to only use icons as children, but you can provide any JSX.

### ProgressBar.Value

The value is rendered underneath the `ProgressBar` and can be utilized to e.g. show the amount of data already downloaded and the total amount of data.
