## versionClient

```js
import { versionClient } from '@dynatrace-sdk/client-automation';
```

### getVersion

**versionClient.getVersion(config): Promise\<[Version](#version)>**

**Required scope:** automation:workflows:read

#### Returns

| Return type         | Status code | Description |
| ------------------- | ----------- | ----------- |
| [Version](#version) | 200         |             |

#### Throws

| Error Type         | Error Message                |
| ------------------ | ---------------------------- |
| ErrorEnvelopeError | Client error \| Server error |

**Code example**

```ts
import { versionClient } from "@dynatrace-sdk/client-automation";

const data = await versionClient.getVersion();
```
