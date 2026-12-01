In order to have all the providers in place for rendering overlays, applying global styles or internationalization, you need to wrap your app in the `AppRoot`. If you're using the `dt-app` to create your app, this is automatically taken care of and you can start working on your app without further ado.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`AppRoot`**

| Attribute           | Value     |
| ------------------- | --------- |
| `data-dt-component` | `AppRoot` |
