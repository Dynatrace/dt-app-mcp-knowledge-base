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
