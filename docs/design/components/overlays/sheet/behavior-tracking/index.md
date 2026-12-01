The `Sheet` component allows you to show additional content in an overlay of your application. It is essential to add at least one focusable element inside the `Sheet` to be keyboard accessible. If none is available the focus will be lost and given to the `window.document` when opening the sheet.

The developer is responsible for the sheet's visibility via the `show` prop. This prop must be updated to false in the `onDismiss` callback to ensure keyboard accessibility.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`Sheet`**

| Attribute           | Value   |
| ------------------- | ------- |
| `data-dt-component` | `Sheet` |
