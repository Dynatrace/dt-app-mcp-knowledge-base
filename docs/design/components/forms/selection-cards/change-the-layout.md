## Change the layout

By default, the cards are arranged in a grid. Set `layout` to `'list'` to show the cards as rows of one list. The list layout only renders the `SelectionCard.Suffix` slot and ignores `SelectionCard.Visual` and `SelectionCard.Content`.

**List**

```tsx
import {
  FormField,
  Label,
  SelectionCard,
  SelectionCards,
} from '@dynatrace/strato-components/forms';
import {
  ContainerIcon,
  DatabaseIcon,
  HostsIcon,
} from '@dynatrace/strato-icons';

const List = () => {
  return (
    <FormField>
      <Label>Monitoring scope</Label>
      <SelectionCards
        // highlight-next-line
        layout="list"
        name="scope"
      >
        <SelectionCard
          value="hosts"
          heading="Hosts"
          description="Monitor servers and virtual machines."
        >
          <SelectionCard.Suffix>
            <HostsIcon />
          </SelectionCard.Suffix>
        </SelectionCard>
        <SelectionCard
          value="containers"
          heading="Containers"
          description="Monitor pods and their workloads."
        >
          <SelectionCard.Suffix>
            <ContainerIcon />
          </SelectionCard.Suffix>
        </SelectionCard>
        <SelectionCard
          value="databases"
          heading="Databases"
          description="Monitor queries and connections."
        >
          <SelectionCard.Suffix>
            <DatabaseIcon />
          </SelectionCard.Suffix>
        </SelectionCard>
      </SelectionCards>
    </FormField>
  );
};
```
