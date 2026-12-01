## Tabs

- Use `AppHeader.Navigation` for main navigational items that must be accessible anytime within the app. Simple, single-page apps don't need `AppHeader.NavigationItem`.
- Include the same navigation items across the entire app and keep their targets consistent.
- If you have more than one `AppHeader.NavigationItem`, always include the app's home, `AppHeader.Logo`, as the first item. This ensures a consistent navigation pattern across apps that works well on all screen sizes.
  - Avoid calling the first item "Home" or "Start". Instead, use a descriptive label.
  - If the app's home summarizes information or data from other parts of the app and acts as an entry point, consider calling it "Overview".
- If there isn't enough space, the tabs collapse into a menu.
- Learn how to [add navigation items](https://public-developer.central.internal.dynatrace.com/design/components/layouts/AppHeader.md#app-navigation).

![Example of correct AppHeader navigation items using the descriptive label "Overview" with no prefix icons, and an incorrect set labeled "Home" with icons on only some items.](../../components-docs-assets/appheader-navitems-light.webp)

### Apps with tabs

- Use tabs to segment flows if your app has several high-level features for exploring data, or if your users have different goals, levels of knowledge, or access.
- Include `AppHeader.Logo`, `AppHeader.Navigation`, and the action items.

![Two AppHeader examples: a correct one showing the app logo and name followed by the first tab, which is selected, then a second tab. The incorrect example on the right shows the app logo and name followed by the second tab, entirely skipping the first tab.](../../components-docs-assets/appheader-tabs-do-dont-light.webp)

### Apps without tabs

- Skip tabs if your app has only one primary flow, use case, or way to explore data, so users can focus directly on the data.
- Include `AppHeader.Navigation` with only `AppHeader.Logo` inside it, and the action items. Don't add `AppHeader.NavigationItem`.

![Correct AppHeader without tabs, showing the app icon and name on the left and the settings and help action items on the right.](../../components-docs-assets/appheader-no-tabs-do-light.webp)
