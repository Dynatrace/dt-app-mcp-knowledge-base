## workflowsClient

```js
import { workflowsClient } from '@dynatrace-sdk/client-automation';
```

### createWorkflow

**workflowsClient.createWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

Creates a workflow and sets usages

#### Parameters

| Name                   | Type                              | Description                                                                                                                     |
| ---------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess     | boolean                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.body (required) | [WorkflowCreate](#workflowcreate) |                                                                                                                                 |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 201         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.createWorkflow({
  body: { title: "..." },
});
```

### deleteTrashedWorkflow

**workflowsClient.deleteTrashedWorkflow(config): Promise\<void>**

**Required scope:** automation:workflows:write

Permanently delete a workflow that is in the trash. Returns 404 if the workflow does not exist or is not in the trash.

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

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
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.deleteTrashedWorkflow({
  id: "...",
});
```

### deleteWorkflow

**workflowsClient.deleteWorkflow(config): Promise\<void>**

**Required scope:** automation:workflows:write

Move the workflow to trash (`trash=true`) or permanently delete it (`trash=false` or omitted). Trashed workflows can be permanently deleted via `/trash/workflows/{id}`.

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |
| config.trash                    | boolean | When `true`, moves the workflow to trash instead of permanently deleting it. Trashed workflows are hidden from all list and detail endpoints.<br /><br />**Default:** `false`                                                                                                                                                                                                                                                            |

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
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.deleteWorkflow({
  id: "...",
});
```

### deleteWorkflowDraft

**workflowsClient.deleteWorkflowDraft(config): Promise\<void>**

**Required scope:** automation:workflows:write

Delete the workflow draft. If the workflow is undeployed, it will be deleted as well.

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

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
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.deleteWorkflowDraft({
  id: "...",
});
```

### deployWorkflowDraft

**workflowsClient.deployWorkflowDraft(config): Promise\<[WorkflowDraft](#workflowdraft)>**

**Required scope:** automation:workflows:write

Deploy the draft, making it the live workflow.

A rejected workflow definition is answered with a 400 whose `details` contain
the errors keyed by the invalid property, e.g. `{"title": ["This field is required."]}`.

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type                     | Status code | Description                              |
| ------------------------------- | ----------- | ---------------------------------------- |
| [WorkflowDraft](#workflowdraft) | 200         | Workflow has been deployed successfully. |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.deployWorkflowDraft({
  id: "...",
});
```

### duplicateWorkflow

**workflowsClient.duplicateWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

#### Parameters

| Name                   | Type                                      | Description                                                                                                                     |
| ---------------------- | ----------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess     | boolean                                   | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.body (required) | [DuplicationRequest](#duplicationrequest) |                                                                                                                                 |
| config.id (required)   | string                                    | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 201         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.duplicateWorkflow({
  id: "...",
  body: {},
});
```

### exportWorkflow

**workflowsClient.exportWorkflow(config): Promise\<[WorkflowExport](#workflowexport)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type                       | Status code | Description |
| --------------------------------- | ----------- | ----------- |
| [WorkflowExport](#workflowexport) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.exportWorkflow({
  id: "...",
});
```

### exportWorkflowDraft

**workflowsClient.exportWorkflowDraft(config): Promise\<[WorkflowExport](#workflowexport)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  |                                                                                                                                 |

#### Returns

| Return type                       | Status code | Description |
| --------------------------------- | ----------- | ----------- |
| [WorkflowExport](#workflowexport) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.exportWorkflowDraft({
  id: "...",
});
```

### exportWorkflowDraftTemplate

**workflowsClient.exportWorkflowDraftTemplate(config): Promise\<[WorkflowTemplate](#workflowtemplate)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  |                                                                                                                                 |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [WorkflowTemplate](#workflowtemplate) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data =
  await workflowsClient.exportWorkflowDraftTemplate({
    id: "...",
  });
```

### exportWorkflowHistoryRecord

**workflowsClient.exportWorkflowHistoryRecord(config): Promise\<[WorkflowExport](#workflowexport)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                      | Type    | Description                                                                                                                     |
| ------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess        | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required)      | string  | A UUID string identifying this workflow.                                                                                        |
| config.version (required) | string  | Pattern: `^[\d]+$`                                                                                                              |

#### Returns

| Return type                       | Status code | Description |
| --------------------------------- | ----------- | ----------- |
| [WorkflowExport](#workflowexport) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data =
  await workflowsClient.exportWorkflowHistoryRecord({
    id: "...",
    version: "...",
  });
```

### exportWorkflowHistoryRecordTemplate

**workflowsClient.exportWorkflowHistoryRecordTemplate(config): Promise\<[WorkflowTemplate](#workflowtemplate)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                      | Type    | Description                                                                                                                     |
| ------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess        | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required)      | string  | A UUID string identifying this workflow.                                                                                        |
| config.version (required) | string  | Pattern: `^[\d]+$`                                                                                                              |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [WorkflowTemplate](#workflowtemplate) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data =
  await workflowsClient.exportWorkflowHistoryRecordTemplate(
    { id: "...", version: "..." },
  );
```

### exportWorkflowTemplate

**workflowsClient.exportWorkflowTemplate(config): Promise\<[WorkflowTemplate](#workflowtemplate)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type                           | Status code | Description |
| ------------------------------------- | ----------- | ----------- |
| [WorkflowTemplate](#workflowtemplate) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.exportWorkflowTemplate({
  id: "...",
});
```

### getTrashedWorkflow

**workflowsClient.getTrashedWorkflow(config): Promise\<[TrashedWorkflow](#trashedworkflow)>**

**Required scope:** automation:workflows:read

Get a single workflow that is in the trash. Returns 404 if the workflow does not exist or is not in the trash.

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type                         | Status code | Description |
| ----------------------------------- | ----------- | ----------- |
| [TrashedWorkflow](#trashedworkflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getTrashedWorkflow({
  id: "...",
});
```

### getTrashedWorkflows

**workflowsClient.getTrashedWorkflows(config): Promise\<[PaginatedTrashedWorkflowList](#paginatedtrashedworkflowlist)>**

**Required scope:** automation:workflows:read

List workflows that have been moved to trash based on the current user access (or all users with `adminAccess`).

#### Parameters

| Name               | Type    | Description                                                                                                                     |
| ------------------ | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.limit       | number  | Number of results per page. Values above 100 are reduced to 100.                                                                |
| config.offset      | number  | The initial index from which to return the results.                                                                             |
| config.ordering    | string  | Which field to use when ordering the results.                                                                                   |

#### Returns

| Return type                                                   | Status code | Description |
| ------------------------------------------------------------- | ----------- | ----------- |
| [PaginatedTrashedWorkflowList](#paginatedtrashedworkflowlist) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getTrashedWorkflows();
```

### getWorkflow

**workflowsClient.getWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflow({
  id: "...",
});
```

### getWorkflowActions

**workflowsClient.getWorkflowActions(config): Promise\<Array\<string>>**

**Required scope:** automation:workflows:read

Return list of actions assigned to tasks in a given Workflow.

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type | Status code | Description |
| ----------- | ----------- | ----------- |
| void        | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflowActions({
  id: "...",
});
```

### getWorkflowDraft

**workflowsClient.getWorkflowDraft(config): Promise\<[WorkflowDraft](#workflowdraft)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  |                                                                                                                                 |

#### Returns

| Return type                     | Status code | Description |
| ------------------------------- | ----------- | ----------- |
| [WorkflowDraft](#workflowdraft) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflowDraft({
  id: "...",
});
```

### getWorkflowHistoryRecord

**workflowsClient.getWorkflowHistoryRecord(config): Promise\<[WorkflowHistoryRecord](#workflowhistoryrecord)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                      | Type    | Description                                                                                                                     |
| ------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess        | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required)      | string  | A UUID string identifying this workflow.                                                                                        |
| config.version (required) | string  | Pattern: `^[\d]+$`                                                                                                              |

#### Returns

| Return type                                     | Status code | Description |
| ----------------------------------------------- | ----------- | ----------- |
| [WorkflowHistoryRecord](#workflowhistoryrecord) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflowHistoryRecord(
  { id: "...", version: "..." },
);
```

### getWorkflowHistoryRecords

**workflowsClient.getWorkflowHistoryRecords(config): Promise\<[PaginatedChangeHistory](#paginatedchangehistory)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.all           | boolean | When false, the latest historical record is not returned.<br /><br />**Default:** `false`                                       |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |
| config.limit         | number  | Number of results per page. Values above 100 are reduced to 100.                                                                |
| config.offset        | number  | The initial index from which to return the results.                                                                             |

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
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data =
  await workflowsClient.getWorkflowHistoryRecords({
    id: "...",
  });
```

### getWorkflowTask

**workflowsClient.getWorkflowTask(config): Promise\<[Task](#task)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                         | Type    | Description                                                                                                                     |
| ---------------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess           | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required)         | string  |                                                                                                                                 |
| config.workflowId (required) | string  |                                                                                                                                 |

#### Returns

| Return type   | Status code | Description |
| ------------- | ----------- | ----------- |
| [Task](#task) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflowTask({
  id: "...",
  workflowId: "...",
});
```

### getWorkflowTasks

**workflowsClient.getWorkflowTasks(config): Promise\<[Tasks](#tasks)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                 | Type    | Description                                                                                                                     |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess   | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.id (required) | string  | A UUID string identifying this workflow.                                                                                        |

#### Returns

| Return type     | Status code | Description |
| --------------- | ----------- | ----------- |
| [Tasks](#tasks) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflowTasks({
  id: "...",
});
```

### getWorkflows

**workflowsClient.getWorkflows(config): Promise\<[PaginatedWorkflowList](#paginatedworkflowlist)>**

**Required scope:** automation:workflows:read

#### Parameters

| Name                                      | Type              | Description                                                                                                                                                                                                                                                                                                          |
| ----------------------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess                        | boolean           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                      |
| config.alertGroups                        | Array\<string>    | Alert group names. Returns workflows whose event trigger references at least one of them. Repeat the parameter for multiple values.                                                                                                                                                                                  |
| config.id                                 | string            |                                                                                                                                                                                                                                                                                                                      |
| config.isDeployed                         | boolean           |                                                                                                                                                                                                                                                                                                                      |
| config.lastExecutionStateIn               | Array\<string>    | Multiple values may be separated by commas.                                                                                                                                                                                                                                                                          |
| config.limit                              | number            | Number of results per page. Values above 100 are reduced to 100.                                                                                                                                                                                                                                                     |
| config.modificationInfoLastModifiedBy     | Array\<string>    | Multiple values may be separated by commas.                                                                                                                                                                                                                                                                          |
| config.offset                             | number            | The initial index from which to return the results.                                                                                                                                                                                                                                                                  |
| config.ordering                           | string            | Which field to use when ordering the results.                                                                                                                                                                                                                                                                        |
| config.owner                              | string            |                                                                                                                                                                                                                                                                                                                      |
| config.ownerType                          | "GROUP" \| "USER" |                                                                                                                                                                                                                                                                                                                      |
| config.search                             | string            | A search term.                                                                                                                                                                                                                                                                                                       |
| config.throttleIsLimitHit                 | boolean           | Deprecated. Filters workflows whose event trigger was deactivated because its limit was hit.                                                                                                                                                                                                                         |
| config.triggerScheduleIsFaulty            | boolean           |                                                                                                                                                                                                                                                                                                                      |
| config.triggerType                        | Array\<string>    | Match workflows with at least one of these trigger types. Multiple values may be separated by commas. Accepts `Schedule`, `Event` and `Manual` (case-insensitive) and the detailed types `CUSTOM`, `DAVIS_PROBLEM`, `DAVIS_EVENT`, `FIXED_INTERVAL`, `TIME_OF_DAY`, `CRON` and `MANUAL`. Unknown values are ignored. |
| config.type                               | string            |                                                                                                                                                                                                                                                                                                                      |
| config.unacknowledgedSkippedScheduleAtGte | string            |                                                                                                                                                                                                                                                                                                                      |
| config.unacknowledgedSkippedScheduleAtLte | string            |                                                                                                                                                                                                                                                                                                                      |

#### Returns

| Return type                                     | Status code | Description |
| ----------------------------------------------- | ----------- | ----------- |
| [PaginatedWorkflowList](#paginatedworkflowlist) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.getWorkflows();
```

### patchWorkflow

**workflowsClient.patchWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

#### Parameters

| Name                            | Type                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.body (required)          | [WorkflowUpdate](#workflowupdate) |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string                            | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string                            | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.patchWorkflow({
  id: "...",
  body: {},
});
```

### resetWorkflowThrottles

**workflowsClient.resetWorkflowThrottles(config): Promise\<[WorkflowThrottlesResetStatus](#workflowthrottlesresetstatus)>**

**Required scope:** automation:workflows:write

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type                                                   | Status code | Description |
| ------------------------------------------------------------- | ----------- | ----------- |
| [WorkflowThrottlesResetStatus](#workflowthrottlesresetstatus) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.resetWorkflowThrottles({
  id: "...",
});
```

### restoreTrashedWorkflow

**workflowsClient.restoreTrashedWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

Restore a trashed workflow back to the active workflow list. When `isDeployed` is `true` (default), the workflow's triggers are reactivated. When `false`, the workflow is restored as draft-only with no active triggers. The workflow keeps the actor it had when it was trashed. If you are not allowed to use that actor, the restore fails with status 403 and error code `actorNotPermitted`, and the workflow stays in the trash. The actor is returned in `error.details.actor`. Set `useCallerAsActor` to `true` to restore the workflow with yourself as actor instead.

#### Parameters

| Name                            | Type                                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean                                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.body (required)          | [RestoreTrashedWorkflow](#restoretrashedworkflow) |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string                                            | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string                                            | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.restoreTrashedWorkflow({
  id: "...",
  body: {},
});
```

### restoreWorkflowHistoryRecord

**workflowsClient.restoreWorkflowHistoryRecord(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

Restores the workflow to the specified history version which is deployed afterward. If you are not allowed to use the actor of that version, the restore fails with status 403 and error code `actorNotPermitted`, and the workflow stays unchanged. The actor is returned in `error.details.actor`.

#### Parameters

| Name                            | Type    | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | ------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string  | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string  | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |
| config.version (required)       | string  | Pattern: `^[\d]+$`                                                                                                                                                                                                                                                                                                                                                                                                                       |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data =
  await workflowsClient.restoreWorkflowHistoryRecord({
    id: "...",
    version: "...",
  });
```

### runWorkflow

**workflowsClient.runWorkflow(config): Promise\<[Execution](#execution)>**

**Required scope:** automation:workflows:run

Creates an Execution for the Workflow.

#### Parameters

| Name                   | Type                                              | Description                                                                                                                                                   |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess     | boolean                                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                               |
| config.body (required) | [ExecutionInputsRequest](#executioninputsrequest) |                                                                                                                                                               |
| config.id (required)   | string                                            | A UUID string identifying this workflow.                                                                                                                      |
| config.monitor         | boolean                                           | Specifies whether the execution data of the SIMPLE workflow type is available for monitoring until the execution is complete.<br /><br />**Default:** `false` |

#### Returns

| Return type             | Status code | Description                                                                   |
| ----------------------- | ----------- | ----------------------------------------------------------------------------- |
| [Execution](#execution) | 201         | Execution successfully created                                                |
| [Execution](#execution) | 202         | No execution created - execution with uniqueQualifier provided already exists |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.runWorkflow({
  id: "...",
  body: { input: {}, params: {} },
});
```

### runWorkflowDraft

**workflowsClient.runWorkflowDraft(config): Promise\<[Execution](#execution)>**

**Required scope:** automation:workflows:run

Creates a draft execution of the workflow draft, or of the workflow if it isn't deployed.

Runs are always monitored, and they count against the per-user rate limit of monitored runs (429 when exceeded).

#### Parameters

| Name                   | Type                                              | Description                                                                                                                     |
| ---------------------- | ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess     | boolean                                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false` |
| config.body (required) | [ExecutionInputsRequest](#executioninputsrequest) |                                                                                                                                 |
| config.id (required)   | string                                            |                                                                                                                                 |

#### Returns

| Return type             | Status code | Description                                                                   |
| ----------------------- | ----------- | ----------------------------------------------------------------------------- |
| [Execution](#execution) | 201         | Execution successfully created                                                |
| [Execution](#execution) | 202         | No execution created - execution with uniqueQualifier provided already exists |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.runWorkflowDraft({
  id: "...",
  body: { input: {}, params: {} },
});
```

### updateWorkflow

**workflowsClient.updateWorkflow(config): Promise\<[Workflow](#workflow)>**

**Required scope:** automation:workflows:write

#### Parameters

| Name                            | Type                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean                           | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.body (required)          | [WorkflowUpdate](#workflowupdate) |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string                            | A UUID string identifying this workflow.                                                                                                                                                                                                                                                                                                                                                                                                 |
| config.optimisticLockingVersion | string                            | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type           | Status code | Description |
| --------------------- | ----------- | ----------- |
| [Workflow](#workflow) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.updateWorkflow({
  id: "...",
  body: {},
});
```

### updateWorkflowDraft

**workflowsClient.updateWorkflowDraft(config): Promise\<[WorkflowDraft](#workflowdraft)>**

**Required scope:** automation:workflows:write

Update the draft of a workflow, or the workflow itself if it isn't deployed.
A deployed workflow without a draft gets one, and for a workflow that doesn't
exist yet, an undeployed workflow is created. Creating is answered with a 201,
updating with a 200.

A rejected workflow definition is answered with a 400 whose `details` contain
the errors keyed by the invalid property, e.g. `{"title": ["This field is required."]}`.

#### Parameters

| Name                            | Type                                          | Description                                                                                                                                                                                                                                                                                                                                                                                                                              |
| ------------------------------- | --------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| config.adminAccess              | boolean                                       | Allow access to all workflows/executions - additionally requires **automation:workflows:admin**<br /><br />**Default:** `false`                                                                                                                                                                                                                                                                                                          |
| config.body (required)          | [WorkflowDraftRequest](#workflowdraftrequest) |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.id (required)            | string                                        |                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| config.optimisticLockingVersion | string                                        | Token from `optimisticLockingVersion` of the last read of the workflow. If it differs from the current one, e.g. because someone else modified the workflow or its draft, nothing is changed and the request fails with status 409 and error code `optimisticLockingConflict`. The error details contain the sent value as `expectedVersion` and the current one as `currentVersion`. Without this parameter the write is unconditional. |

#### Returns

| Return type                     | Status code | Description                                            |
| ------------------------------- | ----------- | ------------------------------------------------------ |
| [WorkflowDraft](#workflowdraft) | 200         | Workflow draft has been updated                        |
| [WorkflowDraft](#workflowdraft) | 201         | Workflow draft or undeployed workflow has been created |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { workflowsClient } from "@dynatrace-sdk/client-automation";

const data = await workflowsClient.updateWorkflowDraft({
  id: "...",
  body: { title: "..." },
});
```
