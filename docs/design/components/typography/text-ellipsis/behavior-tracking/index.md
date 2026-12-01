Use the `TextEllipsis` component to truncate text and show an ellipsis whenever there is insufficient space to render the entire text. While some of our Strato components provide ellipsis out of the box, you need to take care of this yourself when writing your own components.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`TextEllipsis`**

| Attribute           | Value          |
| ------------------- | -------------- |
| `data-dt-component` | `TextEllipsis` |
