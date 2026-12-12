## Show a question

`FeedbackThumbs` has no label prop, because the layout belongs to your app. Place a text next to the buttons and connect it with `aria-labelledby`.

**WithQuestion**

```tsx
import { FeedbackThumbs } from '@dynatrace/strato-components/buttons';
import { Flex } from '@dynatrace/strato-components/layouts';
import { Paragraph } from '@dynatrace/strato-components/typography';

const WithQuestion = () => {
  return (
    <Flex alignItems="center" gap={8}>
      <Paragraph id="rows-rating">Do you like Rows?</Paragraph>
      {/* highlight-next-line */}
      <FeedbackThumbs featureName="Rows" aria-labelledby="rows-rating">
        <FeedbackThumbs.CommentForm />
      </FeedbackThumbs>
    </Flex>
  );
};
```
