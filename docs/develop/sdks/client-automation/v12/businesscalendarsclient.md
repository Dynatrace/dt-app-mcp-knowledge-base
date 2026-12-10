## businessCalendarsClient

```js
import { businessCalendarsClient } from '@dynatrace-sdk/client-automation';
```

### createBusinessCalendar

**businessCalendarsClient.createBusinessCalendar(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                   | Type                                              |
| ---------------------- | ------------------------------------------------- |
| config.body (required) | [BusinessCalendarCreate](#businesscalendarcreate) |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 201         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.createBusinessCalendar({
    body: { title: "..." },
  });
```

### deleteBusinessCalendar

**businessCalendarsClient.deleteBusinessCalendar(config): Promise\<void>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                 | Type   | Description                                       |
| -------------------- | ------ | ------------------------------------------------- |
| config.id (required) | string | A UUID string identifying this business calendar. |

#### Returns

| Return type | Status code | Description      |
| ----------- | ----------- | ---------------- |
| void        | 204         | No response body |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.deleteBusinessCalendar({
    id: "...",
  });
```

### duplicateBusinessCalendar

**businessCalendarsClient.duplicateBusinessCalendar(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                   | Type                                      | Description                                       |
| ---------------------- | ----------------------------------------- | ------------------------------------------------- |
| config.body (required) | [DuplicationRequest](#duplicationrequest) |                                                   |
| config.id (required)   | string                                    | A UUID string identifying this business calendar. |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 201         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.duplicateBusinessCalendar({
    id: "...",
    body: {},
  });
```

### getBusinessCalendar

**businessCalendarsClient.getBusinessCalendar(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:read

#### Parameters

| Name                 | Type   | Description                                       |
| -------------------- | ------ | ------------------------------------------------- |
| config.id (required) | string | A UUID string identifying this business calendar. |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.getBusinessCalendar({
    id: "...",
  });
```

### getBusinessCalendarHistoryRecord

**businessCalendarsClient.getBusinessCalendarHistoryRecord(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:read

#### Parameters

| Name                      | Type   | Description                                       |
| ------------------------- | ------ | ------------------------------------------------- |
| config.id (required)      | string | A UUID string identifying this business calendar. |
| config.version (required) | string | Pattern: `^[\d]+$`                                |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.getBusinessCalendarHistoryRecord(
    { id: "...", version: "..." },
  );
```

### getBusinessCalendarHistoryRecords

**businessCalendarsClient.getBusinessCalendarHistoryRecords(config): Promise\<[PaginatedChangeHistory](#paginatedchangehistory)>**

**Required scope:** automation:calendars:read

#### Parameters

| Name                 | Type    | Description                                                                               |
| -------------------- | ------- | ----------------------------------------------------------------------------------------- |
| config.all           | boolean | When false, the latest historical record is not returned.<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this business calendar.                                         |
| config.limit         | number  | Number of results per page. Values above 100 are reduced to 100.                          |
| config.offset        | number  | The initial index from which to return the results.                                       |

#### Returns

| Return type                                       | Status code | Description |
| ------------------------------------------------- | ----------- | ----------- |
| [PaginatedChangeHistory](#paginatedchangehistory) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.getBusinessCalendarHistoryRecords(
    { id: "..." },
  );
```

### getBusinessCalendars

**businessCalendarsClient.getBusinessCalendars(config): Promise\<[PaginatedBusinessCalendarList](#paginatedbusinesscalendarlist)>**

**Required scope:** automation:calendars:read

#### Parameters

| Name            | Type   | Description                                                      |
| --------------- | ------ | ---------------------------------------------------------------- |
| config.limit    | number | Number of results per page. Values above 100 are reduced to 100. |
| config.offset   | number | The initial index from which to return the results.              |
| config.ordering | string | Which field to use when ordering the results.                    |
| config.search   | string | A search term.                                                   |

#### Returns

| Return type                                                     | Status code | Description |
| --------------------------------------------------------------- | ----------- | ----------- |
| [PaginatedBusinessCalendarList](#paginatedbusinesscalendarlist) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.getBusinessCalendars();
```

### patchBusinessCalendar

**businessCalendarsClient.patchBusinessCalendar(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                   | Type                                              | Description                                       |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------- |
| config.body (required) | [BusinessCalendarUpdate](#businesscalendarupdate) |                                                   |
| config.id (required)   | string                                            | A UUID string identifying this business calendar. |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.patchBusinessCalendar({
    id: "...",
    body: {},
  });
```

### restoreBusinessCalendarHistoryRecord

**businessCalendarsClient.restoreBusinessCalendarHistoryRecord(config): Promise\<void>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                      | Type   | Description                                       |
| ------------------------- | ------ | ------------------------------------------------- |
| config.id (required)      | string | A UUID string identifying this business calendar. |
| config.version (required) | string | Pattern: `^[\d]+$`                                |

#### Returns

| Return type | Status code | Description      |
| ----------- | ----------- | ---------------- |
| void        | 200         | No response body |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.restoreBusinessCalendarHistoryRecord(
    { id: "...", version: "..." },
  );
```

### updateBusinessCalendar

**businessCalendarsClient.updateBusinessCalendar(config): Promise\<[BusinessCalendar](#businesscalendar)>**

**Required scope:** automation:calendars:write

#### Parameters

| Name                   | Type                                              | Description                                       |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------- |
| config.body (required) | [BusinessCalendarUpdate](#businesscalendarupdate) |                                                   |
| config.id (required)   | string                                            | A UUID string identifying this business calendar. |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [BusinessCalendar](#businesscalendar) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { businessCalendarsClient } from "@dynatrace-sdk/client-automation";

const data =
  await businessCalendarsClient.updateBusinessCalendar({
    id: "...",
    body: {},
  });
```
