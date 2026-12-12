## Behavior tracking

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
