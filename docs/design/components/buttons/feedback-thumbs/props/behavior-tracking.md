## Behavior tracking

Each thumb has `data-dt-properties="value:up"` or `data-dt-properties="value:down"`, so you can tell the two thumbs apart.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`FeedbackThumbs`**

| Attribute            | Value                   |
| -------------------- | ----------------------- |
| `data-dt-properties` | `` `value:${thumbs}` `` |
| `data-dt-component`  | `FeedbackThumbs`        |
