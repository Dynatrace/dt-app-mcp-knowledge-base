## Create filters with AI

Set the `aiAssist` prop to let users describe a filter in natural language. Davis CoPilot translates the prompt into a filter statement and writes it into the field. Set `aiAssist` to `true` to use the defaults, or pass an object to configure it:

- `conversationStarters`: example prompts that users can select before they enter their first prompt.
- `supplementaryContext`: domain knowledge the model needs and the `validatorMap` cannot express, such as which key a term refers to or what a value means.

The FilterField builds the instructions for the model from your `validatorMap` and your `parserConfig`. They tell the model which keys, values, and operators are valid. The more precisely you describe your data in the `validatorMap`, the better the results. The FilterField adds the `supplementaryContext` to these instructions and sends them with every prompt, together with the current value of the field.

**AiAssist**

```tsx
import { useState } from 'react';

import { FilterField } from '@dynatrace/strato-components/filters';
import type { FilterFieldValidatorMap } from '@dynatrace/strato-components/filters';

const validatorMap = {
  keyPredicates: [
    {
      key: 'status',
      valueType: 'String',
      valuePredicate: ['ERROR', 'WARN', 'INFO'],
    },
    {
      key: 'container.name',
      valueType: 'String',
      valuePredicate: { type: 'String' },
    },
    {
      key: 'content',
      valueType: 'String',
      valuePredicate: { type: 'String' },
    },
  ],
} satisfies FilterFieldValidatorMap;

const AiAssist = () => {
  const [value, setValue] = useState('');

  return (
    <FilterField
      aria-label="Filter log records"
      value={value}
      onChange={setValue}
      validatorMap={validatorMap}
      autoSuggestions
      // highlight-start
      aiAssist={{
        conversationStarters: [
          'errors from the checkout service',
          'logs mentioning timeout',
          'which keys can I filter by?',
        ],
        supplementaryContext: `The user is filtering log records.
- "errors" or "failures" means status = ERROR
- A bare service name refers to the container: container.name = *name*
- Log message text has no dedicated field, search it with content = *text*`,
      }}
      // highlight-end
    />
  );
};
```

### Requirements

- Your app has `@dynatrace-sdk/client-davis-copilot` installed. It is an optional peer dependency of `@dynatrace/strato-components`.
- Your app requests the `davis-copilot:conversations:execute` scope.

The FilterField reports AI results through `onChange`, the same way as a user edit. It replaces its whole value with the result and does not call `onFilter`, so the user still applies the filter. There is no confirm step. An invalid result is applied too, and the field shows its usual validation errors.

### Close the overlay

Closing the overlay doesn't cancel a running request. When the result arrives, the FilterField applies it. Closing the overlay after a result ends the conversation, so the next prompt starts a new one and **Undo** is gone. Clearing the field starts a new conversation, unless a request is running. That request keeps running and its result replaces the value.

### Prompts without a filter

The FilterField tells the model to always return its best filter statement, even for vague prompts. When the user asks a question, for example about the filter syntax or the available keys, the model answers without a statement. The overlay then shows the answer only. In the example, select "which keys can I filter by?" to see this. The field value doesn't change, `onChange` isn't called, and no **Undo** is offered.

### Undo a result

**Undo** reverts the last applied result. It disappears once the user edits the field, because undoing would discard that edit.

### When AI is unavailable

If Davis CoPilot is not available, the FilterField renders no **Create filter with AI** button and works as usual. Davis CoPilot is unavailable when the peer dependency is missing, the app lacks the scope, or the environment has not enabled it.

If a request fails, the overlay shows an error message and a **Retry** button that sends the same prompt again. The field value doesn't change.
