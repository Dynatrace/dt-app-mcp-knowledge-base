## Preview

Use `phase="preview"` for features you release to validate assumptions, gather feedback, and refine functionality before a broader release. Users should expect:

- Core functionality works, but UX will be polished and performance will be optimized.
- Limitations to scalability and certain advanced features.
- Support led by the product team with Dynatrace support participation.

How you indicate preview depends on its scope: an [entire app](#entire-app-is-in-preview) or [specific features](#specific-features-are-in-preview).

### Entire app is in preview

- Use the `releasePhase` prop on `AppHeader.Logo`. It shows the indicator next to the app name and handles the spacing. Don't place a `ReleasePhaseIndicator` manually. See [AppHeader](https://public-developer.central.internal.dynatrace.com/design/components/layouts/AppHeader.md#indicate-release-phase-of-app) for instructions.

![An AppHeader for the app "Clouds" with a "Preview" chip next to the app name, marked with the number 1.](https://public-developer.central.internal.dynatrace.com/assets/images/releasephaseindicator-app-header-light-61d683dc8ea8af9cf26d92898722ef0f.webp)

1. Release phase indicator for entire app, enabled by the `releasePhase` prop on `AppHeader.Logo`.

### Specific features are in preview

Add `ReleasePhaseIndicator` components with `phase="preview"` next to specific features within the UI, including:

- New navigation routes such as **Explorer** or **Alert templates**.
- Smaller features embedded in the interface, such as a new button, setting, or functionality.
- Preview sections or panels within existing screens.

If a feature spans multiple locations in the UI, provide a single indicator at the most visible and relevant anchor point rather than adding indicators everywhere. Add additional indicators only when discoverability or functional independence requires it.

![An app header with a "Preview" chip next to the "Explorer" tab and a "Preview" chip next to the "Alert templates" tab, each marked with the number 1.](https://public-developer.central.internal.dynatrace.com/assets/images/releasephaseindicator-position-routes-light-cb0be5a8e53ceb4aca49a4118aa07645.webp)

1. Release phase indicator, placed directly next to the feature it describes.

This approach highlights the parts of the app that are in preview, providing users with clarity and transparency while encouraging feedback for improvement.

- Leave a `Spacings.Size4` gap between the indicator and the feature. The component doesn't add spacing itself.
- In menus, add the indicator to the suffix slot of the menu item.
- **Don't** add the phase to the feature name, such as "Explorer (Preview)". Use the indicator instead.

![Correct tabs with a "Preview" chip next to "Explorer" and a "New" chip next to "Alert templates", and incorrect tabs with the phase in parentheses in the labels: "Explorer (Preview)" and "Alert templates (New)".](https://public-developer.central.internal.dynatrace.com/assets/images/releasephaseindicator-position-label-light-6d3f5d75f90df8573c9890c5a759387e.webp)

![A correct menu with a "Preview" chip in the suffix slot of the "AWS" item, and an incorrect menu with the "Preview" chip directly after the "AWS" label.](https://public-developer.central.internal.dynatrace.com/assets/images/releasephaseindicator-position-menu-light-45291852a2467a1a04b440a4f362a78f.webp)
