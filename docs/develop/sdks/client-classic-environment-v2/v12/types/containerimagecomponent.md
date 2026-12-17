### ContainerImageComponent

Information about component type and images registry URI.

| Name     | Type                                                                                                                                                                                                                                                                    | Description                                    |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| imageUri | string                                                                                                                                                                                                                                                                  | Registry URI of the container image component. |
| type     | "activegate" \| "codemodules" \| "database-datasource-executor" \| "sql-extension-executor" \| "dynatrace-sql-extension-executor" \| "eec" \| "logmodule" \| "oneagent" \| "ncc" \| "otel-collector" \| "target-allocator" \| "edge-connect" \| "dbdot" \| "dbdot-slim" | Container image component type.                |
