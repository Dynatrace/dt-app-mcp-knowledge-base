## Menu items

Always include "What's new", "About this app", and the version number. Include the other items if your app has the matching resource, and hide the rest.

### What's new

- Always include "What's new". It shows the release notes and new features of the current and previous app releases.
- Use the `WhatsNewIcon` and the `whatsNew` entry.
- Selecting it opens the release notes in a dismissible modal provided by the Hub.

### Get started

- Include "Get started" to launch the onboarding of your app. If your app has no onboarding in any form, skip this item. Every app should have an onboarding experience.
- Use the `GuideIcon` and the `getStarted` entry.
- Use it to relaunch the onboarding experience and trigger the [guided interaction](https://developer.dynatrace.com/design/foundations/guided-interaction.md) flow.
- If more options are available, list them under a chevron.

### Documentation

- Include "Documentation" to redirect users to the documentation home page of your app. If your app has no documentation in any form, skip this item. Every app should link to relevant documentation.
- Use the `DescriptionIcon` and the `documentation` entry.
- If there is more than one documentation resource, list them in a multi-level menu.

### Keyboard shortcuts

- Include "Keyboard shortcuts" to display the platform-wide and app-specific keyboard shortcuts.
- Use the `KeyboardIcon` and the `keyboardShortcuts` entry.
- Use the [keyboard shortcuts component](https://developer.dynatrace.com/develop/guides/keyboard-shortcuts/display-app-keyboard-shortcuts.md), even if your app has no unique shortcuts.

### Try in Playground

- Include "Try in Playground" to let users explore the app without permissions or data ingestion, so they can see its value without completing the setup.
- Use the `PlayIcon` and the `playground` entry.
- Link directly to your app in the Playground demo environment. Don't link to Playground Launchpads or other pages.

### Share feedback

- Include "Share feedback" to let users give feedback, make suggestions, or report issues about your app.
- Use the `FeedbackIcon` and the `feedback` entry.
- Link users directly to your app's discussion thread in Dynatrace Community to [gather user feedback](https://developer.dynatrace.com/design/foundations/guided-interaction.md#gather-feedback). If you use another channel, link to an app-specific support community or feedback form, or trigger an app-specific survey.
- Don't link to a generic page, such as the Dynatrace Community home page, where no one actively tracks the feedback.

### About this app

- Always include "About this app". It leads users to the detail page of your app in the Hub, where they can learn more about it.
- Use the `InformationIcon` and the `about` entry.

### Version number

- Always include the version number. It identifies the current build of the app running in this environment.
- `HelpMenu` shows the version as a non-interactive menu item, taken from your app's version. Don't make it interactive.
- Use [semantic versioning](https://semver.org/#summary) to increment your releases. The menu shows the version of the installed app, so list that same version number in the release notes of each release.
