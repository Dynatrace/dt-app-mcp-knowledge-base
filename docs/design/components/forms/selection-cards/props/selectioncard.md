## SelectionCard

The `SelectionCard` component renders a card within `SelectionCards`.

**`SelectionCardProps`**

| Prop                 | Type        | Default | Description                                                                                                                                                                                                          |
| -------------------- | ----------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `value` (required)   | `string`    |         | Value used to identify the card within its group.                                                                                                                                                                    |
| `heading` (required) | `string`    |         | Heading of the card. It is the accessible name of the card.                                                                                                                                                          |
| `description`        | `string`    |         | Secondary text under the heading. It is the accessible description of the card.                                                                                                                                      |
| `disabled`           | `boolean`   |         | Whether the card is disabled. When omitted, the card inherits the \`disabled\` state of the group; an explicit value overrides it.                                                                                   |
| `'aria-disabled'`    | `boolean`   |         | Whether the card is soft-disabled: it is announced as disabled and can't be selected, but stays focusable. When omitted, the card inherits the \`aria-disabled\` state of the group; an explicit value overrides it. |
| `id`                 | `string`    |         | Id of the card's underlying input.                                                                                                                                                                                   |
| `children`           | `ReactNode` |         | Slots of the card. Other children are ignored.                                                                                                                                                                       |
