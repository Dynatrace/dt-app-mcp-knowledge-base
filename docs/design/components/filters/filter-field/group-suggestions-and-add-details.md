## Group suggestions and add details

When suggestions fit into different categories, return multiple groups in the `onSuggest` config and give each a `label` to render a header above it. Add a `details` field to a suggestion for a secondary description shown next to it.

**SuggestionDetailsAndGroups**

```tsx
import { useCallback, useState } from 'react';

import { Button } from '@dynatrace/strato-components/buttons';
import {
  FilterField,
  FilterFieldSuggestion,
  FilterFieldSuggestionsCallback,
  isFilterFieldListNode,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
} from '@dynatrace/strato-components/forms';
import { Grid } from '@dynatrace/strato-components/layouts';
import { RefreshIcon, PlayIcon } from '@dynatrace/strato-icons';

const recommendedKeySuggestions = [{ value: 'Cluster' }, { value: 'Health' }];

const otherKeySuggestions = [
  { value: 'Age' },
  { value: 'Container count' },
  { value: 'Namespace' },
  { value: 'Namespace labels' },
  { value: 'Workload warning events' },
];

const valueSuggestions: Record<string, FilterFieldSuggestion[]> = {
  Health: [{ value: 'healthy' }, { value: 'unhealthy' }],
  Cluster: [
    { value: 'k8s-cluster-loadtest' },
    { value: 'k8s-cluster-loadtest-sm' },
    { value: 'k8s-cluster-e2e' },
    { value: 'aws-topology' },
    { value: 'local-dev' },
  ],
  'Workload warning events': [{ value: 'yes' }, { value: 'no' }],
  Namespace: [
    { value: 'kube-public' },
    { value: 'kube-scheduler' },
    { value: 'local-dev-namespace-1' },
    { value: 'local-dev-namespace-2' },
    { value: 'local-dev-namespace-3' },
  ],
  'Namespace labels': [
    { value: 'kubernetes.io/metadata.name : ab-cd-1' },
    { value: 'kubernetes.io/metadata.name : kube-public' },
  ],
};

/**
 * Shows the example of the FilterField with static suggestions.
 */
const SuggestionDetailsAndGroups = () => {
  const [value, setValue] = useState('');
  const [submittedValue, setSubmittedValue] = useState(value);

  const getSuggestions: FilterFieldSuggestionsCallback = useCallback(
    (state) => {
      if (state === undefined) {
        return;
      }

      const { currentTokens, currentStatement } = state;
      for (const currentToken of currentTokens) {
        const { type, token } = currentToken;
        const matchesToken = (suggestion: FilterFieldSuggestion) =>
          isFilterFieldListNode(token) ||
          token.value === '' ||
          suggestion.value
            ?.toLowerCase()
            .includes(token.textValue.toLowerCase());

        switch (type) {
          case 'key':
            // highlight-start
            return {
              Recommended: {
                label: 'Recommended',
                suggestions: recommendedKeySuggestions.filter(matchesToken),
              },
              Other: {
                label: 'Other',
                suggestions: otherKeySuggestions.filter(matchesToken),
              },
            };
          // highlight-end
          case 'value':
            return {
              value: {
                suggestions: (
                  valueSuggestions[currentStatement?.key?.value ?? ''] ?? []
                ).filter(matchesToken),
              },
            };
        }
      }
    },
    [],
  );

  return (
    <form
      onSubmit={(event) => {
        event.preventDefault();
        setSubmittedValue(value);
      }}
    >
      <FormField>
        <Grid gridTemplateColumns="1fr auto" gap={4}>
          <FilterField
            aria-label="Filter data"
            defaultValue={value}
            onChange={setValue}
            // highlight-next-line
            onSuggest={getSuggestions}
            autoSuggestions
          />
          <Button
            variant={value !== submittedValue ? 'accent' : 'emphasized'}
            color={value !== submittedValue ? 'primary' : 'neutral'}
            type="submit"
          >
            <Button.Prefix>
              {value === submittedValue ? <RefreshIcon /> : <PlayIcon />}
            </Button.Prefix>
            {value === submittedValue ? 'Refresh' : 'Update'}
          </Button>
        </Grid>
        <FormFieldMessages />
      </FormField>
    </form>
  );
};
```
