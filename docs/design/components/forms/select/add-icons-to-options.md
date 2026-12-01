## Add icons to options

You can add an icon before an option's label with `Select.Prefix` or after it with `Select.Suffix` inside `Select.Option`. `Select.Prefix` can also be used inside the `Select.DisplayValue` slot, as shown [above](https://public-developer.central.internal.dynatrace.com/design/components/forms/Select.md#show-custom-display-value).

**PrefixSuffix**

```tsx
import { Select } from '@dynatrace/strato-components/forms';
import { AppEngineIcon, AppsIcon } from '@dynatrace/strato-icons';

const PrefixSuffix = () => {
  return (
    <Select>
      <Select.Content>
        <Select.Option value="app">
          {/* highlight-start */}
          <Select.Prefix>
            <AppEngineIcon />
          </Select.Prefix>
          {/* highlight-end */}
          App engine
          {/* highlight-start */}
          <Select.Suffix>
            <AppsIcon />
          </Select.Suffix>
          {/* highlight-end */}
        </Select.Option>
      </Select.Content>
    </Select>
  );
};
```
