## Action items

- Use action items for settings and help, which users need to reach anytime within the app.
- Include the same action items across the entire app and keep their functionality consistent.
- Place the action items in the top-right corner of the app header, with settings on the left and the [help menu](https://developer.dynatrace.com/design/components/layouts/HelpMenu/usage.md) on the right.
- Give each action item a hover state with an `aria-label` and a tooltip.
- For consistency with other Dynatrace apps, don't change the icons or order of action items, add labels, or disable hover states.

![AppHeader action items with correct "Settings" and "Help" tooltips on hover.](https://developer.dynatrace.com/assets/images/appheader-actionitems-do-light-84ad7e5c8cdde9d6fe52566c75cabd74.webp)

![Incorrect AppHeader action items with text labels next to the settings and help icons.](../../components-docs-assets/appheader-actionitems-dont-light.webp)

### Settings

- If your app has customizable settings, include a visible settings entry point in the AppHeader.
- If the Settings app has a relevant section, link the settings item to it.

### Help menu

Include an app-specific help menu in every app so users can find additional help and information. See [HelpMenu usage](https://developer.dynatrace.com/design/components/layouts/HelpMenu/usage.md) for guidance on the entries, their proper order, and structure.
