## State announcements

`SelectionCards` handles state announcements out of the box: the radio button of the selected card is checked, a required group is marked as required, and an invalid group exposes its error message on every card.

- **Do** use `aria-disabled` instead of `disabled` when users need to reach a card that isn't available, for example to read a tooltip that explains why. Cards with `disabled` are removed from the tab order.
