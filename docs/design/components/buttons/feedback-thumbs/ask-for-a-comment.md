## Ask for a comment

Add `FeedbackThumbs.CommentForm` to open the Hub feedback form when the user clicks a thumb. The clicked thumb is preselected. The user can change it and add an optional comment. **Submit** records the rating with the comment. **Cancel** records the rating without a comment, because the click on the thumb is the rating.

`FeedbackThumbs.CommentForm` renders nothing. It works at any depth inside `FeedbackThumbs`, for example in a wrapper component.

**WithCommentForm**

```tsx
import { FeedbackThumbs } from '@dynatrace/strato-components/buttons';

const WithCommentForm = () => {
  return (
    <FeedbackThumbs featureName="Rows" aria-label="Rate rows">
      {/* highlight-next-line */}
      <FeedbackThumbs.CommentForm />
    </FeedbackThumbs>
  );
};
```
