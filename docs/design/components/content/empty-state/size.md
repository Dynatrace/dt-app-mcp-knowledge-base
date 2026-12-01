## Size

Use the optional `size` prop, which has a default value, to provide a suitable variation for your use case. When you set `size` to `large`, the layout is responsive based on the width of its parent container. Alternatively, set `size` to `auto` to adapt the size itself to the width of the parent container.

### Default

**SizeDefault**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { EmptyState } from '@dynatrace/strato-components/content';
import { ExternalLink } from '@dynatrace/strato-components/typography';

const SizeDefault = () => {
  return (
    <EmptyState>
      <EmptyState.Visual>
        <EmptyState.VisualPreset context="generic" type="something-wrong" />
      </EmptyState.Visual>
      <EmptyState.Title>
        Tell the user what happened in the title
      </EmptyState.Title>
      <EmptyState.Details>
        In the details, explain what to do next, who to contact, or where to go.
      </EmptyState.Details>
      <EmptyState.Actions>
        <Button color="primary" variant="accent">
          Action 1
        </Button>
        <Button color="neutral" variant="default">
          Action 2
        </Button>
      </EmptyState.Actions>
      <EmptyState.Footer>
        Include any relevant{' '}
        <ExternalLink href="https://www.dynatrace.com">link here</ExternalLink>
      </EmptyState.Footer>
    </EmptyState>
  );
};
```

### Small

**SizeSmall**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { EmptyState } from '@dynatrace/strato-components/content';
import { ExternalLink } from '@dynatrace/strato-components/typography';

const SizeSmall = () => {
  return (
    <EmptyState
      // highlight-next-line
      size="small"
    >
      <EmptyState.Visual>
        <EmptyState.VisualPreset context="query" type="create-new" />
      </EmptyState.Visual>
      <EmptyState.Title>
        Tell the user what happened in the title
      </EmptyState.Title>
      <EmptyState.Details>
        In the details, explain what to do next, who to contact, or where to go.
      </EmptyState.Details>
      <EmptyState.Actions>
        <Button color="primary" variant="accent">
          Action 1
        </Button>
        <Button color="neutral" variant="default">
          Action 2
        </Button>
      </EmptyState.Actions>
      <EmptyState.Footer>
        Include any relevant{' '}
        <ExternalLink href="https://www.dynatrace.com">link here</ExternalLink>
      </EmptyState.Footer>
    </EmptyState>
  );
};
```

### Large

With `size="large"`, the visual is placed next to the content. When the parent container is narrower than 704 px, the visual is stacked above the content instead.

**SizeLarge**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { EmptyState } from '@dynatrace/strato-components/content';
import { ExternalLink } from '@dynatrace/strato-components/typography';

const SizeLarge = () => {
  return (
    <EmptyState
      // highlight-next-line
      size="large"
    >
      <EmptyState.Visual>
        <EmptyState.VisualPreset context="table" type="no-result" />
      </EmptyState.Visual>
      <EmptyState.Title>
        Tell the user what happened in the title
      </EmptyState.Title>
      <EmptyState.Details>
        In the details, explain what to do next, who to contact, or where to go.
      </EmptyState.Details>
      <EmptyState.Actions>
        <Button color="primary" variant="accent">
          Action 1
        </Button>
        <Button color="neutral" variant="default">
          Action 2
        </Button>
      </EmptyState.Actions>
      <EmptyState.Footer>
        Include any relevant{' '}
        <ExternalLink href="https://www.dynatrace.com">link here</ExternalLink>
      </EmptyState.Footer>
    </EmptyState>
  );
};
```

### Auto

With `size="auto"`, the empty state adapts its size to the width of its parent container.

| Parent width     | Size      |
| ---------------- | --------- |
| Less than 700 px | `small`   |
| 700–999 px       | `default` |
| 1,000 px or more | `large`   |

To limit how large the empty state can get, set the `maxSize` prop. For example, with `maxSize="default"`, the empty state stays `default` even when the parent container is 1,000 pixels or wider.

The heading level of the title follows the resulting size, so it changes when the parent container is resized. To keep a fixed heading level, set `as` on `EmptyState.Title`.

**SizeAuto**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { EmptyState } from '@dynatrace/strato-components/content';
import { ExternalLink } from '@dynatrace/strato-components/typography';

const SizeAuto = () => {
  return (
    <EmptyState
      // highlight-next-line
      size="auto"
    >
      <EmptyState.Visual>
        <EmptyState.VisualPreset context="table" type="no-result" />
      </EmptyState.Visual>
      <EmptyState.Title>You have no dashboards</EmptyState.Title>
      <EmptyState.Details>
        Create a new dashboard or import an existing one from a JSON file.
      </EmptyState.Details>
      <EmptyState.Actions>
        <Button color="primary" variant="accent">
          New dashboard
        </Button>
        <Button color="neutral" variant="default">
          Import dashboard
        </Button>
      </EmptyState.Actions>
      <EmptyState.Footer>
        Alternatively, you can have a look at your{' '}
        <ExternalLink href="https://www.dynatrace.com">
          shared dashboards
        </ExternalLink>
      </EmptyState.Footer>
    </EmptyState>
  );
};
```
