Use the `ExternalLink` component to link to resources outside the user's current Dynatrace environment, such as Dynatrace documentation, or third-party sites. It always opens in a new tab and displays an external link icon.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`ExternalLink`**

| Attribute           | Value          |
| ------------------- | -------------- |
| `data-dt-component` | `ExternalLink` |
