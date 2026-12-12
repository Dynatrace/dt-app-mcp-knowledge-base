## When to apply changes

### In a composition

If `TimeframeSelector` is part of a composition with a dedicated apply button, users click the apply button to fetch the data for the first time. After the data has been fetched, apply changes immediately, without requiring another click on the apply button.

### Standalone

If `TimeframeSelector` is standalone or part of a composition without an apply button, apply changes when users select a timeframe in the `TimeframeSelector` overlay.
