## Action items

- Use action items for settings and help, which users need to reach anytime within the app.
- Include the same action items across the entire app and keep their functionality consistent.
- Place the action items in the top-right corner of the AppHeader, with settings on the left and the help menu on the right.
- Give each action item a hover state with an `aria-label` and a tooltip.
- For consistency with other Dynatrace apps, don't change the icons or order of action items, add labels, or disable hover states.

![AppHeader action items with correct "Settings" and "Help" tooltips on hover.](https://public-developer.central.internal.dynatrace.com/assets/images/appheader-actionitems-do-light-84ad7e5c8cdde9d6fe52566c75cabd74.webp)

![Incorrect AppHeader action items with text labels next to the settings and help icons.](../../components-docs-assets/appheader-actionitems-dont-light.webp)

### Settings

- If your app has customizable settings, include a visible settings entry point in the AppHeader.
- If the Settings app has a relevant section, link the settings item to it.

### Help menu

- Include an app-specific help menu in every app so users can find additional help and information.
- Use the standard entries in this order: What's new, Get started, Documentation, Keyboard shortcuts, Try in Playground, Share feedback, and About this app. Learn more about the [HelpMenu](https://public-developer.central.internal.dynatrace.com/design/components/layouts/HelpMenu.md).
- Hide options that aren't available for your app, such as "Keyboard shortcuts" or "Try in Playground".
- Don't create a custom design, change the order of the items or their icons, or use prefix and suffix icons in the same menu.

![Two correct help menus: one with all standard items, and one with the unavailable items hidden.](https://public-developer.central.internal.dynatrace.com/assets/images/appheader-helpmenu-do-light-fba08385fd0f1753ee63cee9a8f4bf5d.webp)

![An incorrect custom help menu with a Release notes item, a Documentation section with a divider and three links, and a Leave feedback item. Some items have suffix icons without prefix icons.](https://public-developer.central.internal.dynatrace.com/assets/images/appheader-helpmenu-dont-light-84d1a7dbef6ea2fd0e6568d481356b09.webp)
