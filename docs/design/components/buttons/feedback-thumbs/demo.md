## Demo

`FeedbackThumbs` lets users rate a feature with thumbs up or down. A click records the rating right away. The Dynatrace Hub records it and confirms it for one second, so your app sends no events itself. The component only works within the AppShell.

**Basic**

```tsx
import { FeedbackThumbs } from '@dynatrace/strato-components/buttons';

const Basic = () => {
  return (
    <FeedbackThumbs
      featureName="Base query editor"
      aria-label="Rate the base query editor"
    />
  );
};
```

Set `featureName` to the name of the rated feature that users see. The Hub stores it as `feedbackType`, in lowercase with hyphens. Keep the name stable across releases, and don't add instance IDs such as a dashboard ID, because each new value creates a new `feedbackType`.
