## Control the selected space

`SpaceSelector` works controlled and uncontrolled. Use `value` and `onChange` to control it, or `defaultValue` to set the initial space and let the component keep track of the selection. `onChange` returns the selected option. For a space, that is the same object you passed in `options`.

**Controlled**

```tsx
import { useState } from 'react';

import {
  SpaceSelector,
  type SpaceSelectorOption,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  Label,
  type SelectSingleValue,
} from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';
import { Text } from '@dynatrace/strato-components/typography';

const spaces = [
  { id: 'production', name: 'Production' },
  { id: 'staging', name: 'Staging' },
  { id: 'development', name: 'Development' },
];

const Controlled = () => {
  const [space, setSpace] = useState<SelectSingleValue<SpaceSelectorOption>>(
    spaces[0],
  );

  return (
    <Flex flexDirection="column" gap={16}>
      <FormField>
        <Label>Space</Label>
        <SpaceSelector options={spaces} value={space} onChange={setSpace} />
      </FormField>
      <Text>{`Selected space: ${space?.name ?? 'none'}`}</Text>
    </Flex>
  );
};
```

A `value` whose `id` matches none of the `options` is not shown as selected. The trigger shows the placeholder, the same as when no space is selected. This also applies to the `unassigned` and `environment` options when they are not in `options`, or when another special option comes first.
