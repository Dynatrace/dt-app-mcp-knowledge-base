## Disable

Disable the whole group with the `disabled` prop on `SelectionCards`, or individual cards with the `disabled` prop on `SelectionCard`. A disabled card can't be focused, and its interactive content can't be used.

Use `aria-disabled` instead to keep cards focusable, for example when a tooltip explains why a card isn't available. The interactive content of an `aria-disabled` card stays usable.

**Disabled**

```tsx
import {
  FormField,
  Label,
  SelectionCard,
  SelectionCards,
} from '@dynatrace/strato-components/forms';
import { Link } from '@dynatrace/strato-components/typography';

const Disabled = () => {
  return (
    <FormField>
      <Label>Retention period</Label>
      <SelectionCards name="retention">
        <SelectionCard
          value="10-days"
          heading="10 days"
          description="Included in your plan."
        />
        <SelectionCard
          value="35-days"
          heading="35 days"
          description="Not available in your region."
          // highlight-next-line
          disabled
        />
        <SelectionCard
          value="1-year"
          heading="1 year"
          description="Requires the extended retention add-on."
          // highlight-next-line
          aria-disabled
        >
          <SelectionCard.Content>
            <Link href="https://docs.dynatrace.com" target="_blank">
              Learn about extended retention
            </Link>
          </SelectionCard.Content>
        </SelectionCard>
      </SelectionCards>
    </FormField>
  );
};
```
