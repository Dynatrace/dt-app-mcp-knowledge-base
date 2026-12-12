## Control state

To control the selection, pass the `value` prop and an `onChange` handler. `onChange` receives the value of the selected card. Use `null` when no card is selected. To let `SelectionCards` manage its own state, use the `defaultValue` prop instead.

**Controlled**

```tsx
import { useState } from 'react';

import {
  FormField,
  Label,
  SelectionCard,
  SelectionCards,
} from '@dynatrace/strato-components/forms';
import { Flex } from '@dynatrace/strato-components/layouts';
import { Text } from '@dynatrace/strato-components/typography';

const Controlled = () => {
  const [scope, setScope] = useState<string | null>(null);

  return (
    <Flex flexDirection="column" gap={16}>
      <FormField>
        <Label>Monitoring scope</Label>
        <SelectionCards
          // highlight-start
          value={scope}
          onChange={setScope}
          // highlight-end
          name="scope"
        >
          <SelectionCard
            value="hosts"
            heading="Hosts"
            description="Monitor servers and virtual machines."
          />
          <SelectionCard
            value="containers"
            heading="Containers"
            description="Monitor pods and their workloads."
          />
          <SelectionCard
            value="databases"
            heading="Databases"
            description="Monitor queries and connections."
          />
        </SelectionCards>
      </FormField>
      <Text>Selected scope: {scope ?? 'none'}</Text>
    </Flex>
  );
};
```
