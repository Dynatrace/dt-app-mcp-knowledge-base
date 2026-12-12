## Accessible names and roles

`SpaceSelector` is built on [Select](https://developer.dynatrace.com/design/components/forms/Select.md), so it provides the same list semantics.

- **Do** wrap the `SpaceSelector` in a `FormField` with a `Label` so screen readers announce what the field is for.
- **Do** give every space a `name`. Screen readers announce the name of each option.
- **Don't** rely on the placeholder as the label. It disappears when a space is selected.
