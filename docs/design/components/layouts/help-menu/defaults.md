## Defaults

For guidance on which entries to include, see [Usage](https://developer.dynatrace.com/design/components/layouts/HelpMenu/usage.md). Some entries provide `'default'` as a possible value, which enables default behavior when clicking the entry. Some entries use [intents](https://developer.dynatrace.com/develop/guides/navigation/intents/send-intents.md). For these, you must configure your app correctly so `appId` and `appVersion` are set.

**Defaults**

```tsx
import { HelpMenu } from '@dynatrace/strato-components/layouts';

const Defaults = () => {
  return (
    <HelpMenu
      // highlight-start
      entries={{
        whatsNew: 'default',
        keyboardShortcuts: 'default',
        playground: 'default',
        about: 'default',
      }}
      // highlight-end
    />
  );
};
```
