## App icon and name (home button)

- Use `AppHeader.Logo` to ensure that users can quickly return to your app's home from any place within the app.
- Always link `AppHeader.Logo` to your app's home page. The home page will differ, depending on the app. For example, in an app that manages guardians, the home page could be a list of all the guardians.
- If the app has tabs, link `AppHeader.Logo` to the first tab.
- Include `AppHeader.Logo` across the entire app and keep its target consistent.
- Include the app icon, if available, to create a better visual distinction from `AppHeader.Navigation`.
- Don't use the app icon or app name to represent a tab.
- To show that the whole app is in preview, early access, new, or deprecated, use the `releasePhase` prop on `AppHeader.Logo`. Learn more about [ReleasePhaseIndicator](https://public-developer.central.internal.dynatrace.com/design/components/content/ReleasePhaseIndicator.md).
- Learn how to [customize the app logo](https://public-developer.central.internal.dynatrace.com/design/components/layouts/AppHeader.md#customize-app-logo).
