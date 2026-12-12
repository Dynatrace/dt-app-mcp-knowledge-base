## Demo

`FeedbackButton` opens the feedback form of the Dynatrace Hub, the same form as the `HelpMenu` entry `feedback: 'default'`. The Hub records the feedback, so your app sends no events itself. The component only works within the AppShell.

**Basic**

```tsx
import { FeedbackButton } from '@dynatrace/strato-components/buttons';

const Basic = () => {
  return <FeedbackButton featureName="Query results" />;
};
```
