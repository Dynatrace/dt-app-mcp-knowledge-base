## 3. Show a connections overview in your app

The `ConnectionOverview` component renders a table of connections with built-in create, edit, and delete actions.
Place it inside a [settings widget](https://public-developer.central.internal.dynatrace.com/develop/guides/data/build-app-settings-widget.md#expose-the-form-in-settings) so users can manage their connections from the app's settings panel.
It renders an inline form for creating and editing connections. Use the `MyThirdPartyServiceConnectionForm` component from [step 2](#2-build-the-connection-form).

```tsx title="settings/my-third-party-connection-management.widget.tsx" untestable
import { AppRoot } from '@dynatrace/strato-components/core';
import { ToastContainer } from '@dynatrace/strato-components/notifications';
import { ConnectionOverview } from '@dynatrace/connectors-management';
import { MyThirdPartyServiceConnectionForm } from '../ui/app/components/MyThirdPartyServiceConnectionForm';
import React from 'react';
import * as ReactDom from 'react-dom/client';
import './my-third-party-connection-management.css';

const rootElement = document.getElementById('root');
if (rootElement) {
  const root = ReactDom.createRoot(rootElement);

  root.render(
    <AppRoot>
      <ToastContainer />
      <ConnectionOverview schemaId="connection" defaultValues={{ url: 'https://example.com' }}>
        {({ mode }) => <MyThirdPartyServiceConnectionForm mode={mode} />}
      </ConnectionOverview>
    </AppRoot>,
  );
} else {
  console.error('The root element is not defined');
}
```

For correct styling, add the following CSS file. The settings widget imports it:

```text title="settings/my-third-party-connection-management.css"
*:has(> main) {
  display: flex;
  flex-direction: column;
  height: 100vh;
}

main {
  display: flex;
  flex-direction: column;
  flex: 1;
}
```

The widget is compiled separately from the rest of your app. To let it import the CSS file, add a type declaration for CSS modules:

```ts title="settings/declarations.d.ts" untestable
declare module '*.css';
```

Then reference it in the widget's TypeScript config. The App Toolkit creates this file the first time you run `dt-app dev` or `dt-app build`:

```json title="settings/tsconfig.widget.json"
{
  "compilerOptions": {
    "allowJs": true,
    "strict": true,
    "declaration": true,
    "emitDecoratorMetadata": true,
    "esModuleInterop": true,
    "experimentalDecorators": true,
    "importHelpers": false,
    "jsx": "react",
    "skipLibCheck": true,
    "lib": ["DOM", "DOM.Iterable", "esnext"],
    "module": "ESNext",
    "moduleResolution": "bundler",
    "target": "ESNext"
  },
  "include": ["**/*.widget.tsx", "declarations.d.ts"]
}
```

Run `npx dt-app build` to check that the widget compiles. The terminal output confirms that the settings widget was built.
