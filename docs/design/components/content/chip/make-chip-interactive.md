## Make chip interactive

To make a `Chip` interactive, polymorph it into an interactive component such as `Button` with the `as` property. The polymorphed component wraps all of the chip's content except `Chip.DeleteButton`. The delete button is excluded because it's already a button, and including it would nest one interactive element inside another, which produces accessibility issues.

When the whole chip is interactive, don't add interactive components to `Chip.Prefix`, `Chip.Suffix`, `Chip.Key`, or the chip value, for the same reason. Read more about [nesting interactive elements](https://public-developer.central.internal.dynatrace.com/design/foundations/accessibility.md#interactive-elements-and-aria).

**Polymorphic**

```tsx
import { Button } from '@dynatrace/strato-components/buttons';
import { Chip } from '@dynatrace/strato-components/content';
import { Strong } from '@dynatrace/strato-components/typography';
import { FilterIcon } from '@dynatrace/strato-icons';

const Polymorphic = () => {
  return (
    <Chip
      // highlight-next-line
      as={Button}
      onClick={console.log}
    >
      kxo
      <Strong>25992</Strong>
      <Chip.Suffix>
        <FilterIcon />
      </Chip.Suffix>
    </Chip>
  );
};
```
