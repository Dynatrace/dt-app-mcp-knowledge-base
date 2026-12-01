## Opt-in features in this release

1. Icon visual for EmptyState
2. `validationMode` for form controls

---

> **Opt-in feature:** Icon visual for EmptyState. No existing code requires migration.

**Detect.** Find every `EmptyState.Visual` from `@dynatrace/strato-components/content` whose only child is a single icon component, for example `MagnifyingGlassIcon` from `@dynatrace/strato-icons`. Include aliased imports and local wrappers around `EmptyState`. Skip every `EmptyState.Visual` that holds `EmptyState.VisualPreset`, an image, an inline `svg`, an illustration component or several children. If you cannot tell whether a child is an icon, list it as uncertain and do not propose a change.

**Propose.** Wrap the icon in `EmptyState.VisualIcon`:

```tsx
// Before
<EmptyState.Visual>
  <MagnifyingGlassIcon />
</EmptyState.Visual>

// After
<EmptyState.Visual>
  <EmptyState.VisualIcon>
    <MagnifyingGlassIcon />
  </EmptyState.VisualIcon>
</EmptyState.Visual>
```

**Ask.** For each match, show `file:line` and the diff. Tell the consumer that the `size` of the `EmptyState` now sets the icon size: 20px for `small`, 32px for `default` and 40px for `large`. Also tell the consumer that the icon now takes only the space it needs, so the space around it is smaller than before. The visual can change size, so screenshot tests of that screen may change. Offer to apply the change to all matches, to selected ones or to none.

---

> **Opt-in feature:** `validationMode` for form controls. No existing code requires migration.

**Detect.** Find every form control such as `TextInput`, `FilterField` or `SegmentSelector` that renders a value loaded from saved data, for example `defaultValue={savedQuery}`. Include aliased imports and local wrappers. Skip controls that start empty. If you cannot tell whether a value comes from saved data, list the site as uncertain and do not propose a change.

**Propose.** Set the prop on the control:

```tsx
// Before
<TextInput defaultValue={savedName} required />

// After
<TextInput defaultValue={savedName} required validationMode="on-mount" />
```

**Ask.** For each match, show `file:line` and the diff. Tell the consumer that errors of an invalid initial value show right away and that `onValidityChange` reports them with `trigger: 'initial'`. A control that mounts empty and gets its value later shows its required error until the value arrives. Offer to apply the change to all matches, to selected ones or to none.

---

The tab stop of the `CodeEditor` and `DQLEditor` from `@dynatrace/strato-components` is now a visually hidden button which repeats their label, prefixed with "Edit". Label queries such as `getByLabel('My label')` can find both elements, so query the editable content by role instead:

```tsx
page.getByRole('textbox', { name: 'My label' });
```

Editors with foldable sections have one more tab stop after the editor, for the fold buttons.

---

Search the app for `dtVisualRefreshEnabled`. Remove every assignment such as `globalThis.dtVisualRefreshEnabled = false;` or `globalThis.dtVisualRefreshEnabled = true;`. The flag is no longer read by `@dynatrace/strato-components`, and all components render the refreshed design.

If the app opted out with `false`, tell the consumer that screenshot tests of their app will change to the refreshed design.
