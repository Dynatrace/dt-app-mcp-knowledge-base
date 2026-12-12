## Demo

Wrap one `SelectionCard` per option in `SelectionCards`. Each card needs a `value` and a `heading`, and can have a `description`. The whole card is selectable.

Add content to a card with slots:

- `SelectionCard.Visual`: an image or icons at the top of the card
- `SelectionCard.Suffix`: a logo or icon at the end of the heading
- `SelectionCard.Content`: additional content below the description

Interactive elements inside the slots, such as links or buttons, stay usable and don't select the card.

**Basic**

```tsx
import {
  FormField,
  Label,
  SelectionCard,
  SelectionCards,
} from '@dynatrace/strato-components/forms';
import { Text } from '@dynatrace/strato-components/typography';
import {
  ContainerIcon,
  DatabaseIcon,
  HostsIcon,
} from '@dynatrace/strato-icons';

const Basic = () => {
  return (
    <FormField>
      <Label>Monitoring scope</Label>
      <SelectionCards name="scope">
        <SelectionCard
          value="hosts"
          heading="Hosts"
          description="Monitor servers and virtual machines."
        >
          <SelectionCard.Visual>
            <HostsIcon />
          </SelectionCard.Visual>
          <SelectionCard.Content>
            <Text>CPU, memory, and disk metrics</Text>
          </SelectionCard.Content>
        </SelectionCard>
        <SelectionCard
          value="containers"
          heading="Containers"
          description="Monitor pods and their workloads."
        >
          <SelectionCard.Visual>
            <ContainerIcon />
          </SelectionCard.Visual>
          <SelectionCard.Content>
            <Text>Resource usage and restarts</Text>
          </SelectionCard.Content>
        </SelectionCard>
        <SelectionCard
          value="databases"
          heading="Databases"
          description="Monitor queries and connections."
        >
          <SelectionCard.Visual>
            <DatabaseIcon />
          </SelectionCard.Visual>
          <SelectionCard.Content>
            <Text>Slow queries and connection pools</Text>
          </SelectionCard.Content>
        </SelectionCard>
      </SelectionCards>
    </FormField>
  );
};
```
