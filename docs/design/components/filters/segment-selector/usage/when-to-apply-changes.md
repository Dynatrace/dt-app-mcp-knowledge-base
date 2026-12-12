## When to apply changes

### With external apply button

If `SegmentSelector` is part of a filter composition with an apply button, users click the apply button to fetch the data for the first time. After the data has been fetched, apply changes immediately, without requiring another click on the apply button.

### Without external apply button

If `SegmentSelector` is standalone or part of a filter composition without an apply button, apply changes when the apply button in the `SegmentSelector` overlay is pressed.
