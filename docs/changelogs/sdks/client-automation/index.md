@dynatrace-sdk/client-automation

## 12.1.0 (2026-12-23) \{#1210}

### Minor changes

- Add `EventTriggersClient.validateEventTrigger` to validate an event trigger configuration in a single call without saving it. It takes an `EventTriggerValidateRequest` and returns an `EventTriggerValidationResponse`.
- Add the models `EventTriggerValidateRequest`, `EventTriggerValidationResponse`, `EventTriggerValidationErrorDetails`, `MatcherError`, `MatcherErrorField` (deprecated enum), `MatcherErrorPosition`, `MatcherLength` and `MatcherLengthSections`.
- Add the optional `primaryFieldsTags` (new `PrimaryFieldsTags` type) and `primaryFieldsTagsMatch` (`'all' | 'any'`) properties to `DavisEventConfig` and `DavisProblemConfig`, to match Davis events and problems by primary Grail fields and tags.
- Clarify in the docs for `customFilter` and `query` that only DQL matcher expressions are supported, not the full DQL feature set.

## 12.0.1 (2026-12-14) \{#1201}

### Patch changes

- Operations now delegate sending the request and handling the response and errors to `@dynatrace-sdk/http-client`, which makes the client's bundle smaller. The minimum required versions are now `@dynatrace-sdk/http-client` `^1.6.1` and `@dynatrace-sdk/shared-errors` `^1.1.1`. Error classes, names and messages are unchanged, apart from these differences (APPDEV-17293):
  - A response body that can't be decoded throws `InvalidResponseError` instead of `DataTypeError`, with the `DataTypeError` as its `nestedError`. Code that checks `instanceof DataTypeError` or `name === 'DataTypeError'` no longer matches. Use `isInvalidResponseError`, which matches both.
  - Calling an operation without its required `acceptType`, which only untyped code can do, throws `InvalidResponseError` instead of an `ApiClientError` named `UnexpectedError`.
  - An error for an undeclared status always carries the response error as `cause`.
  - An empty `default` response passes its text body to `ClientRequestError`.
  - An `InvalidResponseError` for a success response is named after the actual status instead of the first declared one.

## 12.0.0 (2026-12-09) \{#1200}

### Major changes

- BREAKING: Remove the `OnceTrigger` interface and the `OnceTriggerType` enum, and drop `OnceTrigger` from the `ScheduleTrigger` union (now `CronTrigger | TimeTrigger | IntervalTrigger`). Remove code that creates or narrows to `type: 'once'` schedule triggers.
- BREAKING: Remove the `valid` and `error` fields from `SchedulePreview`, and make `nextExecutions` required (`Date[]`). `SchedulesClient.previewSchedule` now rejects an invalid schedule with a 400 error instead of returning `valid: false`. Handle the error instead of reading `valid` or `error`.

### Minor changes

- Add `ExpressionPreviewClient` and `expressionPreviewClient` with `previewExpression()`, plus the `ExpressionPreview`, `ExpressionPreviewRequest`, `PreviewWorkflow`, `PreviewWorkflowInput`, `SimulatedContext`, `SimulatedContextEvent`, `SimulatedContextInput` and `SimulatedContextTaskResults` types.
- Add workflow draft methods to `WorkflowsClient`: `getWorkflowDraft()`, `updateWorkflowDraft()`, `deleteWorkflowDraft()`, `deployWorkflowDraft()`, `runWorkflowDraft()`, `exportWorkflowDraft()` and `exportWorkflowDraftTemplate()`, plus the `WorkflowDraft`, `WorkflowDraftRequest`, `WorkflowDraftInput` and `WorkflowDraftRequestInput` types.
- `SchedulesClient.previewSchedule()` is no longer marked as deprecated.

## 11.1.0 (2026-12-03) \{#1110}

### Minor changes

- Add the optional `useCallerAsActor` field to `RestoreTrashedWorkflow`. When `true`, a trashed workflow is restored with the caller as its actor, without checking the actor it had when it was trashed.

## 11.0.0 (2026-12-01) \{#1100}

### Major changes

- BREAKING: Rename exported response types. Update imports to the new names: `BusinessCalendarResponse` → `BusinessCalendar`, `PaginatedBusinessCalendarResponseList` → `PaginatedBusinessCalendarList`, `EventTriggerPreviewResponse` → `EventTriggerPreview`, `GetSettingsResponse` → `GetSettings`, `GetSettingsResponseScopes` → `GetSettingsScopes`, `RulePreviewResponse` → `RulePreview`, `SchedulePreviewResponse` → `SchedulePreview`, `VersionResponse` → `Version`, `WebhookHandlerWrite` → `WebhookHandlerRequest`.
- BREAKING: Make most fields on response models required instead of optional. This affects `ActionExecution`, `Execution`, `TaskExecution`, `EnvironmentObject`, `EventTrigger`, `EventTriggerExport`, `Rule`, `Schedule`, `ScheduleExport`, `Workflow`, `WorkflowExport`, `WorkflowList` and `WorkflowDefinitionTemplate`. Code that constructs or mocks these types must now set the fields.
- BREAKING: Make the `WebhookHandler` fields `eventSignatureHeader`, `validationMethod`, `hmacSignatureEncoding`, `hmacSecret`, `hmacSignaturePrefix`, `slackSigningSecret` and `staticSecret` nullable. Handle `null` when reading them.
- BREAKING: Change `WorkflowsClient.exportWorkflowHistoryRecord` to return `Promise<WorkflowExport>` instead of `Promise<Workflow>`. Adjust code that relies on the `Workflow` type.

### Minor changes

- Add the `ScheduleTemplate` and `TriggerTemplate` types.

## 10.1.0 (2026-11-20) \{#1010}

### Minor changes

- Add the optional `includeProblemsWithoutSeverity` field (default `false`) to `DavisProblemConfig`. When `severityThreshold` is set, the Davis problem trigger also fires for problems without a severity. It has no effect without a threshold.

## 10.0.0 (2026-11-16) \{#1000}

### Major changes

- BREAKING: Change `WorkflowTemplateInput` from an interface to the union `WorkflowTemplateConnectionInput | WorkflowTemplateUserInput`, and narrow `type` to `'connection'` or `'userInput'`. Narrow on `type` before reading `schema` or `connectionFilter` from `WorkflowTemplateMetadata.inputs`.

### Minor changes

- Add `WorkflowTemplateConnectionInput` and `WorkflowTemplateUserInput` (`type: 'userInput'`, `dataType`, `label`, `hint`, `placeholder`, `initialValue`, `targets`) for user-entered workflow template inputs.
- Document schedule triggers (`cron`, `interval`, `once`, `time`), `ScheduleFilterParameters` and related schedule models in more detail.

## 9.0.0 (2026-11-11) \{#900}

### Major changes

- BREAKING: Change the `triggerType` parameter of `WorkflowsClient.getWorkflows` from `string` to `string[]`. Wrap an existing single value in an array, for example `['Schedule']`.

### Minor changes

- Add optional `alertGroups?: string[]` to `DavisEventConfig` and `DavisProblemConfig`.
- Add optional `alertGroups?: string[]` filter to `WorkflowsClient.getWorkflows`.
- Add optional `limit` and `offset` parameters to the change-history methods of `WorkflowsClient`, `BusinessCalendarsClient` and `SchedulingRulesClient`. They are returned as `PaginatedChangeHistory`.

### Patch changes

- Updated the minimum required versions of `@dynatrace-sdk/http-client` (`^1.5.2`) and `@dynatrace-sdk/shared-errors` (`^1.1.0`).

## 8.14.1 (2026-10-20) \{#8141}

### Patch changes

- Published packages now include an `exports` map in their `package.json` (with `types`, `require` and `import` conditions), so Node.js resolves the `esm/` output as native ES modules. Previously the `module` field was only honoured by bundlers, so the `type: module` marker in `esm/package.json` had no effect in plain Node.js ESM resolution. Deep imports into `cjs/`, `esm/` or `types/` that are not listed in the map are no longer permitted.

- Updated dependencies

- Updated dependencies

- Updated dependencies

- Updated dependencies

- Updated dependencies

- Updated dependencies

  - @dynatrace-sdk/http-client\@1.5.2
  - @dynatrace-sdk/shared-errors\@1.1.0

## 8.14.0 (2026-10-20) \{#8140}

### Minor changes

- Retire auto-disable of event triggers on repeated execution limit hits and deprecate throttleIsLimitHit query param

## 8.13.0 (2026-09-24) \{#8130}

### Minor changes

- Add the optional `maintenanceWindowTriggerBehavior` field to `DavisProblemConfig`. It accepts `always`, `inside`, or `outside`, and defaults to `always`.

### Patch changes

- A `package.json` containing `{"type":"module"}` is now emitted into the `esm/` output directory of each published package. This allows Node.js and bundlers to correctly identify the ESM output as ES modules without requiring the `.mjs` file extension.

## 8.12.0 (2026-09-11) \{#8120}

### Minor changes

- Add `getTrashedWorkflow` method to get details of a trashed workflow

## 8.11.1 (2026-09-10) \{#8111}

### Patch changes

- Fix URL encoding of path parameters in generated API methods. Path segment values are now properly percent-encoded, preventing issues when IDs contain special characters. (APPDEV-19699, APPDEV-19700)

## 8.11.0 (2026-08-31) \{#8110}

### Minor changes

- Updated the `Task.action` field pattern to align with the AutomationEngine API contract.

## 8.10.0 (2026-08-19) \{#8100}

### Minor changes

- Include isDeployed in trash workflow list response

## 8.9.0 (2026-08-18) \{#890}

### Minor changes

- Restore workflows from trash

## 8.8.0 (2026-08-13) \{#880}

### Minor changes

- Add ordering query param for sorting worklows in trash
- Introduce workflow pause endpoint in Global Dev Ops

## 8.7.0 (2026-08-06) \{#870}

### Minor changes

- Add `getTrashedWorkflows` and `deleteTrashedWorkflow` methods, and a `trash` parameter on `deleteWorkflow` to support moving workflows to trash instead of permanently deleting them.

## 8.6.0 (2026-08-03) \{#860}

### Minor changes

- `TriggerWorkflowDetail` adds `isTaskTest`

## 8.5.0 (2026-07-09) \{#850}
