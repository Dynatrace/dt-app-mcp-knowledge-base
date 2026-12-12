## Change the label

The default label is "Share feedback". Pass a text as `children` to replace it. The label is also the accessible name of the button. Use `variant` to change the emphasis.

**CustomLabel**

```tsx
import { FeedbackButton } from '@dynatrace/strato-components/buttons';

const CustomLabel = () => {
  return (
    <FeedbackButton featureName="Rows" variant="emphasized">
      Give feedback
    </FeedbackButton>
  );
};
```

> **Note**
>
> The feedback form is part of the Hub app. To open it, users need the right to run the Hub app (`app-engine:apps:run`). An admin can limit this right to some apps.
