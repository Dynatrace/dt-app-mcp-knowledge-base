`FilterField` is an advanced, text-based filtering component. It supports complex data filtering with intuitive filter field syntax and auto-suggestions.

Strato sets these `data-dt-*` attributes on the DOM elements of the component, so that Real User Monitoring can track user interactions. They cannot be changed by the consuming application.

**`FilterField`**

| Attribute           | Value         |
| ------------------- | ------------- |
| `data-dt-component` | `FilterField` |

**`ErrorFallback`**

| Attribute               | Value   |
| ----------------------- | ------- |
| `data-dt-children-name` | `Reset` |

**`FilterFieldSuffixButtons`**

| Attribute               | Value      |
| ----------------------- | ---------- |
| `data-dt-children-name` | `ClearAll` |

**`Suggestion`**

| Attribute               | Value        |
| ----------------------- | ------------ |
| `data-dt-children-name` | `Suggestion` |

**`SuggestionsOverlay`**

| Attribute          | Value                         |
| ------------------ | ----------------------------- |
| `data-dt-ancestor` | `` `#${filterFieldRootId}` `` |

**`SuggestionPin`**

| Attribute               | Value                                       |
| ----------------------- | ------------------------------------------- |
| `data-dt-children-name` | `PinUnpin`                                  |
| `data-dt-properties`    | `` `state:${isPinned ? 'unpin' : 'pin'}` `` |

**`SuggestionTips`**

| Attribute               | Value          |
| ----------------------- | -------------- |
| `data-dt-children-name` | `FilterSyntax` |

**`ChipDeleteButton`**

| Attribute               | Value    |
| ----------------------- | -------- |
| `data-dt-children-name` | `Delete` |
