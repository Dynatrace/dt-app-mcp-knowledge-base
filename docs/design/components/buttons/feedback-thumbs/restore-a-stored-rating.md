## Restore a stored rating

Use `defaultValue`, or `value` with `onChange`, to show a rating that your app stored earlier. `onChange` is called after the Hub recorded a rating, only if the recorded thumb is different from the current selection. A controlled `value` cannot prevent a recording, because the Hub records the rating before `onChange` is called.

**StoredRating**

```tsx
import { useState } from 'react';

import {
  FeedbackThumbs,
  type FeedbackThumbsValue,
} from '@dynatrace/strato-components/buttons';

const StoredRating = () => {
  // Load the rating that the app stored earlier, for example from the user's app state.
  const [storedRating, setStoredRating] = useState<FeedbackThumbsValue | null>(
    'up',
  );

  return (
    <FeedbackThumbs
      featureName="Rows"
      aria-label="Rate rows"
      // highlight-next-line
      value={storedRating}
      onChange={setStoredRating}
    />
  );
};
```
