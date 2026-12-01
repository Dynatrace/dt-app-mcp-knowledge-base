Use the `TimeframeSelector` to let users filter data by time, choosing from preset timeframes or entering a custom start and end time.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`TimeframeSelector`**

| Attribute           | Value               |
| ------------------- | ------------------- |
| `data-dt-component` | `TimeframeSelector` |

**`TimeframeSelectorOverlay`**

| Attribute          | Value                               |
| ------------------ | ----------------------------------- |
| `data-dt-ancestor` | `` `#${timeframeSelectorRootId}` `` |

**`Presets`**

| Attribute               | Value                                             |
| ----------------------- | ------------------------------------------------- |
| `data-dt-children-name` | `Preset`                                          |
| `data-dt-properties`    | `` `valueFrom:${item.from},valueTo:${item.to}` `` |

**`StepperButton`**

| Attribute               | Value                         |
| ----------------------- | ----------------------------- |
| `data-dt-children-name` | `StepBackward`, `StepForward` |

**`CustomTimeframeSelector`**

| Attribute               | Value   |
| ----------------------- | ------- |
| `data-dt-children-name` | `Apply` |

**`RecentTimeframes`**

| Attribute               | Value                                                                      |
| ----------------------- | -------------------------------------------------------------------------- |
| `data-dt-children-name` | `Recent`                                                                   |
| `data-dt-properties`    | `` `index:${index},valueFrom:${timeframe.from},valueTo:${timeframe.to}` `` |

**`TimeframeSelectorOverlayFooter`**

| Attribute               | Value       |
| ----------------------- | ----------- |
| `data-dt-children-name` | `LearnMore` |
