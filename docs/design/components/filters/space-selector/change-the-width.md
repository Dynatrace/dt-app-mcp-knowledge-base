## Change the width

The trigger is 250 px wide by default. Use `width` to set another CSS width, `content` to fit the selected name, or `full` to fill the available space.

**Width**

```tsx
import { SpaceSelector } from '@dynatrace/strato-components/filters';
import { FormField, Label } from '@dynatrace/strato-components/forms';

const spaces = [
  { id: 'production', name: 'Production' },
  { id: 'staging', name: 'Staging' },
  { id: 'development', name: 'Development' },
];

const Width = () => {
  return (
    <FormField>
      <Label>Space</Label>
      {/* highlight-next-line */}
      <SpaceSelector options={spaces} width="400px" />
    </FormField>
  );
};
```
