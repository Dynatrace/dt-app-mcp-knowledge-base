## expressionPreviewClient

```js
import { expressionPreviewClient } from '@dynatrace-sdk/client-automation';
```

### previewExpression

**expressionPreviewClient.previewExpression(config): Promise\<[ExpressionPreview](#expressionpreview)>**

**Required scope:** automation:workflows:read

Evaluate every Jinja expression inside a structured value against a workflow.

`expression` can be any JSON value. Its string leaves are evaluated against the
given workflow and returned in place; all other values are returned unchanged.
Task results come from the sample results of the tasks, not from executions.

If any expression fails, the response is a 400 whose `details` contain every
failure, not just the first: under `expression`, keyed by the path of the failing
value (e.g. `headers.Auth` or `body.items[1]`), or as a list when `expression`
itself is the failing string.
Syntax errors carry the line within the failing value in the message, e.g.
`line 2: unexpected '}'`. Failures to build the preview context for `task` are
reported under `task`.

#### Parameters

| Name                   | Type                                                  |
| ---------------------- | ----------------------------------------------------- |
| config.body (required) | [ExpressionPreviewRequest](#expressionpreviewrequest) |

#### Returns

| Return type                             | Status code | Description |
| --------------------------------------- | ----------- | ----------- |
| [ExpressionPreview](#expressionpreview) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { expressionPreviewClient } from "@dynatrace-sdk/client-automation";

const data =
  await expressionPreviewClient.previewExpression({
    body: {
      expression: "someValue",
      workflow: { title: "..." },
    },
  });
```
