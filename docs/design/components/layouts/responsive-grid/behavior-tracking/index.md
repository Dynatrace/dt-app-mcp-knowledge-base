A responsive grid that wraps the [Grid](https://public-developer.central.internal.dynatrace.com/design/components/layouts/Grid.md) component and lets you define the number of columns per pre-defined breakpoints, measured against the grid's own width with CSS container queries.

If the column count does not need to change with the width, use `Grid`.

More information about [CSS container queries](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries).

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`ResponsiveGrid`**

| Attribute           | Value            |
| ------------------- | ---------------- |
| `data-dt-component` | `ResponsiveGrid` |
