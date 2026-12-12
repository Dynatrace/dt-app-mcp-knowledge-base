## Demo

`SpaceSelector` lets users choose a space from a list of spaces passed to `options`. Each option needs an `id` and a `name`, and shows its `name` in the trigger and the list.

**Basic**

```tsx
import { SpaceSelector } from '@dynatrace/strato-components/filters';

const spaces = [
  { id: 'production', name: 'Production' },
  { id: 'staging', name: 'Staging' },
  { id: 'development', name: 'Development' },
];

const Basic = () => {
  return <SpaceSelector options={spaces} />;
};
```
