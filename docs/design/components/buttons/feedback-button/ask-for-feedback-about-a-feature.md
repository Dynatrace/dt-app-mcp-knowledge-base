## Ask for feedback about a feature

Place the button next to the feature that the feedback is about, and set `featureName` to the name that users see. The Hub stores it as `feedbackType`, in lowercase with hyphens, so you can filter the feedback by feature. Keep the name stable across releases, and don't add instance IDs such as a dashboard ID, because each new value creates a new `feedbackType`. Without `featureName`, the Hub stores the feedback as `general`.

**NextToFeature**

```tsx
import { FeedbackButton } from '@dynatrace/strato-components/buttons';
import { Flex } from '@dynatrace/strato-components/layouts';
import { Heading } from '@dynatrace/strato-components/typography';

const NextToFeature = () => {
  return (
    <Flex justifyContent="space-between" alignItems="center">
      <Heading level={3}>Query results</Heading>
      <FeedbackButton featureName="Query results" />
    </Flex>
  );
};
```
