## Accessible names and roles

`SelectionCards` renders a radio group, and each `SelectionCard` contains a radio button. The `heading` of a card is the accessible name of its radio button, and the `description` is its accessible description.

- **Do** label the group with a `Label` inside a `FormField`, or with `aria-label` if no visible label is present.
- **Do** give every interactive element inside the slots its own accessible name, for example an `aria-label` on a button that only shows an icon.
- **Don't** put information that users need to choose a card only into the slots. Screen readers announce the heading and description when a card gets focus.
