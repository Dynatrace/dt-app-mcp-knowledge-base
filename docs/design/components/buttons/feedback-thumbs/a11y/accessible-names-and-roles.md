## Accessible names and roles

- The root has `role="group"`. Without `aria-label` or `aria-labelledby`, the group has the default accessible name "Your rating".
- The buttons have the accessible names "Thumbs up" and "Thumbs down". `aria-pressed` shows the selection.
- While the Hub handles a click, the group has `aria-busy="true"`.
- All default strings are localized.
- **Do** name the group after what users rate, with `aria-label` or with a visible question and `aria-labelledby`, if several ratings are on the same page.
