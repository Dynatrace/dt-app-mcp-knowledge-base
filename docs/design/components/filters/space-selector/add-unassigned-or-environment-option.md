## Add "Unassigned" or "Environment" option

Add an option with the `id` `unassigned` or `environment` to show a special entry. The component shows it on top of the list, without a Space icon, and uses a localized name for it. `onChange` returns the entry with its `id` and the localized name. That is a new object, not the one you passed in `options`, and it replaces the `name` you gave it. Compare it by `id`, not by reference or by name. Your app can then decide what the entry stands for, for example no space at all.

The list can only show one special entry at most. If `options` contain both `unassigned` and `environment`, the component shows the one that comes first in `options` and ignores the other.

**SpecialOptions**

```tsx
import { SpaceSelector } from '@dynatrace/strato-components/filters';
import { FormField, Label } from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';

const spaces = [
  { id: 'production', name: 'Production' },
  { id: 'staging', name: 'Staging' },
  { id: 'development', name: 'Development' },
];

const SpecialOptions = () => {
  return (
    <Flex flexDirection="column" gap={16}>
      <FormField>
        <Label>With an Unassigned option</Label>
        {/* highlight-next-line */}
        <SpaceSelector
          options={[...spaces, { id: 'unassigned', name: 'Unassigned' }]}
        />
      </FormField>
      <FormField>
        <Label>With an Environment option</Label>
        {/* highlight-next-line */}
        <SpaceSelector
          options={[...spaces, { id: 'environment', name: 'Environment' }]}
        />
      </FormField>
    </Flex>
  );
};
```
