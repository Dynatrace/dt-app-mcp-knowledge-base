## Best practices

### Layout

Follow these established Dynatrace filter patterns to maintain consistency and predictability:

- Position filter groups directly above the data they affect.
- Group related filters together.
- Arrange filters from general to specific:

1. Start with `SegmentSelector` (top left).
2. Enable category filters with `FilterBar` or `FilterField`, never both.
3. Place `TimeframeSelector` next.
4. If you use `FilterField`, place the apply button last. See [FilterField usage](https://developer.dynatrace.com/design/components/filters/FilterField/usage.md).
5. Place additional action buttons or menus on the right side of the filter group.

![FilterBar layout](https://developer.dynatrace.com/assets/images/filters-layout-filterbar-light-128cf94a1e7987def24e67c4f5382a86.webp)

![FilterField layout](https://developer.dynatrace.com/assets/images/filters-layout-filterfield-light-25523d1f15ceaf119bdd806add0e5b42.webp)

#### Note about filters in the sidebar

If your app doesn't need `FilterField`, and there are five or fewer filter categories, don't put filters in the sidebar. Use `FilterBar` instead.

In rare cases, a combination of `FilterField` plus a few form component filters in the sidebar may improve filtering experiences by helping users discover which filters exist. In these rare cases:

- [Form components](#form-components) in the sidebar should always be combined with `FilterField` as the primary filter.
- Only put the most important filters in the sidebar. There should never be as many filters in the sidebar as there are filter categories. All filter categories are accessible with `FilterField`.
- The user's selections in the sidebar should be visible in `FilterField` with correct syntax. Likewise, filter statements in `FilterField` should be visible in any corresponding filter in the sidebar.
- Use `Accordion` to enable collapsing filters in the sidebar. The first accordion should be open in the starting state.

### Behavior

#### Starting state

For multiple-selection filters, such as `Select` or `Checkbox` groups:

- Start with all selected if most users will eliminate one or a few values.
- Start with all unselected if most users will select just one or a few values.

#### Persist and share filters

- Persist filter selections, so users can navigate away from a filtered view and return without losing their filters. If your app is based on documents, save the selections in the document. Otherwise, save them in the URL. See [URL sharing and navigation](https://developer.dynatrace.com/develop/guides/navigation/url-sharing.md/).
- Because the selections are saved in the URL or the document, users can share a filtered view. Recipients see the shared view without applying filters manually.

#### No results

- If the applied filters don't return any data, show an empty state where the results would appear, with a call to action that helps users resolve it, such as resetting the filters. Never use an error state for an empty result. See [EmptyState](https://developer.dynatrace.com/design/components/content/EmptyState/usage.md#no-result).

![No results message](https://developer.dynatrace.com/assets/images/filters-no-results-light-8150847724c09231628bd1377ae74b7b.webp)

#### Dynamic vs batch filtering

This guidance applies to `FilterBar` and standalone filter controls. For `FilterField`, always apply filters with a dedicated button or keyboard shortcut, never while users are typing. See [FilterField usage](https://developer.dynatrace.com/design/components/filters/FilterField/usage.md).

##### Use dynamic filtering (immediate update) for

- Single filter controls with instant results.
- Text inputs and selects.
- Applications that respond quickly.

##### Use batch filtering (delayed update) when

- Multiple filter selections are needed for meaningful results.
- Processing time is required.
- Dynamic filtering could incur extra costs for the user or Dynatrace.
- You’re unsure; batch filtering is the safer choice to avoid premature updates that might frustrate users.

### Accessibility

- Use [labels that can be understood](https://styleguide.dynatrace.com/docs/accessibility-and-inclusivity/internationalization/#best-practices-for-internationalization) by most users.
- Provide clear, actionable error messages that help users resolve issues independently, if possible. See [Error messages](https://developer.dynatrace.com/design/patterns/error-messages.md).
- For component-specific accessibility guidance, see the documentation of each filter component.
