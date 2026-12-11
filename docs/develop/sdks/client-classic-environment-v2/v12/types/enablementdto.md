### EnablementDto

Browser monitor enablement settings.

| Name                     | Type                                            | Description                                                                                                                                                              |
| ------------------------ | ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| enableOnGrail (required) | boolean                                         | Enable 3rd gen JS agent reporting. Relevant only for grail-enabled SaaS environments.                                                                                    |
| origin                   | "UNKNOWN" \| "DEFAULT" \| "MONITOR" \| "TENANT" | Indicates the origin of these settings.                                                                                                                                  |
| performanceMetricSource  | "CLASSIC" \| "THE_LATEST_DYNATRACE"           | Source of the metrics used for performance alerting of the browser monitor: CLASSIC or THE_LATEST_DYNATRACE. THE_LATEST_DYNATRACE requires enableOnGrail to be true. |
