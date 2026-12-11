### ExtensionAssetsDto

List of assets imported with the active extension environment configuration.

| Name                | Type                                                | Description                                                                                                                                                   |
| ------------------- | --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| assets (required)   | Array\<[AssetInfoDto](#assetinfodto)>               | The list of the imported assets.                                                                                                                              |
| errors (required)   | Array\<string>                                      | List of errors during asset import                                                                                                                            |
| status (required)   | "WARNING" \| "ERROR" \| "PENDING" \| "UP_TO_DATE" | The status of the assets list. ERROR means at least one asset failed to install, WARNING means the installed assets could not be fully read.                  |
| version (required)  | string                                              | Version of the active extension environment configuration.<br /><br />**Example:** `1.2.3`<br />Pattern: `^(0\|[1-9]\d*)(\.(0\|[1-9]\d*))?(\.(0\|[1-9]\d*))?` |
| warnings (required) | Array\<string>                                      | List of warnings, for example when the imported assets could not be read                                                                                      |
