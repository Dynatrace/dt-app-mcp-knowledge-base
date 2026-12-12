Use the `EmptyState` to communicate that no data is available for a section or view and guide users toward resolving the situation with a clear title, description, and actions.

**`GenericEmptyStateProps`**

```ts
export declare type GenericEmptyStateProps = EmptyStateBaseProps & (EmptyStateAutoSizeProps | EmptyStateFixedSizeProps);
```

### EmptyState.VisualIcon

### EmptyState.VisualPreset

**`EmptyStateVisualPresetProps`**

| Prop                 | Type                                                                                         | Default | Description                                                                      |
| -------------------- | -------------------------------------------------------------------------------------------- | ------- | -------------------------------------------------------------------------------- |
| `context` (required) | `'chart' \| 'document' \| 'generic' \| 'table' \| 'query'`                                   |         | The visual context of the illustration.                                          |
| `type` (required)    | `'something-missing' \| 'no-result' \| 'something-wrong' \| 'create-new' \| 'no-permission'` |         | A visual cue added to the illustration hinting at the reason the state is empty. |

### Illustration cues

> **Tip**
>
> To learn when to use each type or context, see [Visual](https://developer.dynatrace.com/design/components/content/EmptyState/usage.md#visual) in the Usage tab.

| `type`              | Cue           |
| ------------------- | ------------- |
| `something-missing` | Question mark |
| `no-result`         | Empty circle  |
| `something-wrong`   | Cross         |
| `create-new`        | Plus          |
| `no-permission`     | Lock          |
