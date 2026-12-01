## General availability

The general availability (GA) phase communicates stable, fully supported features available to all users. Users will expect the feature to be:

- Fully mature, stable, and production-ready.
- Part of the regular product update cycle.
- Backward compatible with guaranteed long-term support.

How general availability is indicated depends on the scenario: an [app that reached GA](#app-reached-ga) or a [new feature in a GA app](#new-feature-in-a-ga-app).

### App reached GA

The app is now fully available to all users, and so:

- No release phase indicator is given. The app appears as a standard product.
- Use a clean, standard app header. For usage details, see [AppHeader](https://public-developer.central.internal.dynatrace.com/design/components/layouts/AppHeader/usage.md).

![An AppHeader for a generally available app with no release phase chip.](../../components-docs-assets/releasephaseindicator-ga-light.webp)

### New feature in a GA app

When a feature is newly released and GA, you may use a `ReleasePhaseIndicator` with `phase="new"` for 90 to 180 days to highlight the new feature for users.

**Remove** the `phase="new"` indicator:

- When feature adoption reaches the target KPI.
- When the next major feature launches.
- 90 to 180 days after the GA release.

![A "New" chip next to the "Alert templates" tab, and a "New" chip next to the "User interactions" setting.](https://public-developer.central.internal.dynatrace.com/assets/images/releasephaseindicator-new-light-905dbc749bc5b9e8e10aef6e37a3dad8.webp)
