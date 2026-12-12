## React to pasted content

To react to pasted content, implement an `onSuggest` callback and check whether `pastedContent` is included in the provided suggestion types. When it is, you can offer suggestions based on the pasted content, optionally using insertion strategies like `replace-statement` or `replace-all` to turn the raw pasted content into a full statement.

**PastedContent**

```tsx
import { useCallback } from 'react';

import {
  FilterField,
  type FilterFieldSuggestionsCallback,
  type FilterFieldValidatorMap,
} from '@dynatrace/strato-components/filters';
import {
  FormField,
  FormFieldMessages,
  Label,
} from '@dynatrace/strato-components/forms';
import { Container, Flex } from '@dynatrace/strato-components/layouts';
import { Text } from '@dynatrace/strato-components/typography';

const validatorMap: FilterFieldValidatorMap = {
  keyPredicates: [
    {
      key: 'podName',
      valueType: 'String',
      comparisonOperators: ['not-matches-phrase', 'matches-phrase'],
    },
    {
      key: 'healthy',
      valueType: 'Boolean',
    },
  ],
};

const PastedContent = () => {
  const getSuggestions: FilterFieldSuggestionsCallback = useCallback(
    (state) => {
      if (state === undefined) {
        return;
      }

      const { currentTokens } = state;

      for (const currentToken of currentTokens) {
        const { type, token } = currentToken;

        // highlight-next-line
        if (type === 'pastedContent') {
          const matchesPhrase = `podName ~ ${token.textValue}`;
          const notMatchesPhrase = `podName !~ ${token.textValue}`;

          return {
            value: {
              id: 'pasted-content-suggestions',
              label: 'Pasted content suggestion group',
              suggestions: [
                {
                  value: matchesPhrase,
                  details: 'Matches phrase',
                  displayValue: matchesPhrase,
                  // highlight-next-line
                  insertionStrategy: 'replace-statement',
                },
                {
                  value: notMatchesPhrase,
                  details: 'Not matches phrase',
                  displayValue: notMatchesPhrase,
                  // highlight-next-line
                  insertionStrategy: 'replace-statement',
                },
              ],
            },
          };
        }
      }
    },
    [],
  );

  return (
    <Flex flexDirection="column">
      <FormField>
        <Label>Filter field</Label>
        <FilterField
          defaultValue="healthy = true"
          // highlight-next-line
          onSuggest={getSuggestions}
          validatorMap={validatorMap}
          autoSuggestions
        />
        <FormFieldMessages />
      </FormField>

      <Container as={Flex} flexDirection="column" gap={4} paddingY={12}>
        <Text textStyle="base-emphasized">Text to try out pasting</Text>
        <Flex flexDirection="column" gap={0}>
          <Text style={{ userSelect: 'all' }}>pod_(frontend_1)</Text>
          <Text style={{ userSelect: 'all' }}>pod&lt;&gt; service:8080</Text>
          <Text style={{ userSelect: 'all' }}>pod = $backend[1]"v1"</Text>
          <Text style={{ userSelect: 'all' }}>"pod-backend-2"</Text>
        </Flex>
      </Container>
    </Flex>
  );
};
```
