## eventTriggersClient

```js
import { eventTriggersClient } from '@dynatrace-sdk/client-automation';
```

### ~~previewFilter~~

> ⚠️ **Deprecated**

**eventTriggersClient.previewFilter(config): Promise\<[EventTriggerPreview](#eventtriggerpreview)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                   | Type                                                      |
| ---------------------- | --------------------------------------------------------- |
| config.body (required) | [EventTriggerPreviewRequest](#eventtriggerpreviewrequest) |

#### Returns

| Return type                                 | Status code | Description |
| ------------------------------------------- | ----------- | ----------- |
| [EventTriggerPreview](#eventtriggerpreview) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { eventTriggersClient } from "@dynatrace-sdk/client-automation";

const data = await eventTriggersClient.previewFilter({
  body: {
    triggerConfiguration: {
      type: "event",
      value: { query: "..." },
    },
  },
});
```

### validateEventTrigger

**eventTriggersClient.validateEventTrigger(config): Promise\<[EventTriggerValidationResponse](#eventtriggervalidationresponse)>**

**Required scope:** automation:workflows:read

Validate an event trigger configuration in a single call, without saving anything.

#### Parameters

| Name                   | Type                                                        |
| ---------------------- | ----------------------------------------------------------- |
| config.body (required) | [EventTriggerValidateRequest](#eventtriggervalidaterequest) |

#### Returns

| Return type                                                       | Status code | Description |
| ----------------------------------------------------------------- | ----------- | ----------- |
| [EventTriggerValidationResponse](#eventtriggervalidationresponse) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { eventTriggersClient } from "@dynatrace-sdk/client-automation";

const data = await eventTriggersClient.validateEventTrigger(
  {
    body: {
      triggerConfiguration: {
        type: "event",
        value: { query: "..." },
      },
    },
  },
);
```
