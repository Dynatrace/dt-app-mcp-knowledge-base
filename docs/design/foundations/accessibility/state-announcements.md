## State announcements

> **Tip**
>
> Relates to [WCAG 4.1.2](https://www.w3.org/WAI/WCAG22/Understanding/name-role-value) and [WCAG 4.1.3](https://www.w3.org/WAI/WCAG22/Understanding/status-messages).

When a control changes state, for example when a menu opens or an accordion section expands, that change must be communicated programmatically so screen readers can announce it. Without the appropriate state announcement, users who rely on assistive technology wouldn't know whether a panel is open or closed, or whether an action has taken effect.

We support this requirement by ensuring the correct ARIA state attributes on interactive components, so that expanded, collapsed, open, and closed states are conveyed to assistive technologies alongside the control's label.

State changes aren't limited to the control itself. When an action updates another area of the page, such as a details panel, that update must also be announced to assistive technologies without moving focus.

**Example components:** [Accordion](https://developer.dynatrace.com/design/components/content/Accordion/a11y.md), [AvatarGroup](https://developer.dynatrace.com/design/components/content/AvatarGroup/a11y.md), [ChipGroup](https://developer.dynatrace.com/design/components/content/ChipGroup/a11y.md), [DateTimePicker](https://developer.dynatrace.com/design/components/forms/DateTimePicker/a11y.md), [ExpandableText](https://developer.dynatrace.com/design/components/content/ExpandableText/a11y.md), [FilterBar](https://developer.dynatrace.com/design/components/filters/FilterBar/a11y.md), [HelpMenu](https://developer.dynatrace.com/design/components/layouts/HelpMenu/a11y.md), [InformationOverlay](https://developer.dynatrace.com/design/components/content/InformationOverlay/a11y.md), [IntentButton](https://developer.dynatrace.com/design/components/buttons/IntentButton/a11y.md), [Menu](https://developer.dynatrace.com/design/components/navigation/Menu/a11y.md), [NotifyButton](https://developer.dynatrace.com/design/components/buttons/NotifyButton/a11y.md), [Select](https://developer.dynatrace.com/design/components/forms/Select/a11y.md), [SegmentSelector](https://developer.dynatrace.com/design/components/filters/SegmentSelector/a11y.md), [TerminologyOverlay](https://developer.dynatrace.com/design/components/content/TerminologyOverlay/a11y.md), [TimeframeSelector](https://developer.dynatrace.com/design/components/filters/TimeframeSelector/a11y.md)
