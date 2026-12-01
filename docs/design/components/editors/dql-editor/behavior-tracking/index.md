The `DQLEditor` is specifically designed for editing DQL queries.

It further offers syntax highlighting and autocomplete functionality specific to the Dynatrace Query Language (DQL). Once the editor is focused via the keyboard, the user must press `Enter` to start editing and `Escape` to quit editing and return to the keyboard navigation flow.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`DQLEditor`**

| Attribute           | Value       |
| ------------------- | ----------- |
| `data-dt-component` | `DQLEditor` |

**`ErrorFallback`**

| Attribute               | Value   |
| ----------------------- | ------- |
| `data-dt-children-name` | `Reset` |

**`ActionsMenu`**

| Attribute               | Value               |
| ----------------------- | ------------------- |
| `data-dt-children-name` | `OpenDocumentation` |

**`EditorActionsMenu`**

| Attribute               | Value                    |
| ----------------------- | ------------------------ |
| `data-dt-children-name` | `OpenActionsMenu`        |
| `data-dt-ancestor`      | `` `#${editorRootId}` `` |
| `data-dt-children-name` | `Download`               |

**`OffScreenDiagnosticIndicators`**

| Attribute               | Value                |
| ----------------------- | -------------------- |
| `data-dt-children-name` | `ScrollToErrorAbove` |
| `data-dt-children-name` | `ScrollToErrorBelow` |

**`FormatQueryMenuItem`**

| Attribute               | Value         |
| ----------------------- | ------------- |
| `data-dt-children-name` | `FormatQuery` |

**`CopyButton`**

| Attribute               | Value  |
| ----------------------- | ------ |
| `data-dt-children-name` | `Copy` |
