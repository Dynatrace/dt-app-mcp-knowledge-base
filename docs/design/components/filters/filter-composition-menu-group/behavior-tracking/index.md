Renders one menu item per filter operation available for a key/value pair, inside any `Menu` — a table cell menu, a chart context menu, an app-header menu. Selecting an item adds the statement to a `FilterComposition`'s FilterField; a single Remove item clears the key again.

The composition is referenced by `filterCompositionId` rather than by context, so the menu reaches it from anywhere in the app — portalled menus included. Apply is not triggered: the statement lands in the FilterField and the consumer applies as usual.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`FilterCompositionMenuGroup`**

| Attribute               | Value                                |
| ----------------------- | ------------------------------------ |
| `data-dt-children-name` | `FilterCompositionMenuGroupShowMore` |
| `data-dt-children-name` | `FilterCompositionMenuGroupRemove`   |

**`FilterCompositionMenuGroupOperatorItem`**

| Attribute               | Value                                |
| ----------------------- | ------------------------------------ |
| `data-dt-children-name` | `FilterCompositionMenuGroupOperator` |
