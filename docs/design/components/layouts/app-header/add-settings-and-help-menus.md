## Add settings and help menus

Provide an app-specific help menu so users can find additional help and information in a predictable way. Render the `HelpMenu` component within `AppHeader.Menus`. Optionally, you can also supply a custom settings button next to the `HelpMenu`. Be sure to follow the guidance in [HelpMenu usage](https://developer.dynatrace.com/design/components/layouts/HelpMenu/usage.md) to ensure a consistent user experience.

**Menus**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { AppHeader, HelpMenu } from '@dynatrace/strato-components/layouts';
import { Tooltip } from '@dynatrace/strato-components/overlays';
import { SettingIcon } from '@dynatrace/strato-icons';

const Menus = () => {
  return (
    <AppHeader>
      {/* highlight-start */}
      <AppHeader.Menus>
        <Tooltip text="Settings">
          <Button onClick={() => undefined}>
            <Button.Prefix>
              <SettingIcon />
            </Button.Prefix>
          </Button>
        </Tooltip>
        <HelpMenu
          entries={{
            whatsNew: 'default',
            keyboardShortcuts: 'default',
            playground: 'default',
            about: 'default',
          }}
        />
      </AppHeader.Menus>
      {/* highlight-end */}
    </AppHeader>
  );
};
```
