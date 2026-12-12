## Behavior tracking

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`CodeEditor`**

| Attribute           | Value        |
| ------------------- | ------------ |
| `data-dt-component` | `CodeEditor` |

**`ErrorFallback`**

| Attribute               | Value   |
| ----------------------- | ------- |
| `data-dt-children-name` | `Reset` |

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

**`CopyButton`**

| Attribute               | Value  |
| ----------------------- | ------ |
| `data-dt-children-name` | `Copy` |
