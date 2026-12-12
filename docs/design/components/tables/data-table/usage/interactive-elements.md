## Interactive elements

### Interactive rows

- Use interactive rows to show in-context information, such as a detail view, modal, or overlay.
- Don't use interactive rows to move users to a different context, such as a different page. Use a link in a cell instead. See [Interactive content in cells](#interactive-content-in-cells).
- Use interactive rows for the primary action of a row only. Offer secondary actions as [row actions](#row-actions), and if showing in-context information isn't the primary action, use row actions instead.
- In data-heavy tables, [enable interactive rows](https://developer.dynatrace.com/design/components/tables/DataTable.md#enable-interactive-rows) to highlight the row, even if you don't define a primary action.

![A DataTable with a highlighted row under the pointer, showing that a click anywhere on the row triggers an action.](https://developer.dynatrace.com/assets/images/datatable-row-click-light-804c18ac33d1de9830cceea167f9a7f0.webp)

### Interactive content in cells

- Use a `Link` or `ExternalLink` in a cell to move users to a different context, such as a different page.
- Don't use a `Link` or `ExternalLink` to show in-context information, such as a detail view, modal, or overlay. Use [interactive rows](#interactive-rows) instead.
- Use buttons or a menu for actions on the row. See [Row actions](#row-actions).

![A DataTable with linked document names in the first column, a star button, and a menu button in each row.](https://developer.dynatrace.com/assets/images/datatable-interactive-cell-content-light-5ef28c7901c7964b76b18657f673f097.webp)
