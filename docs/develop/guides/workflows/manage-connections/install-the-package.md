## Install the package

```bash untestable
npm install @dynatrace/connectors-management
```

The package has peer dependencies that your app must include. The App Toolkit scaffolding installs most of them. Make sure all of them are available:

```bash untestable
npm install \
  @dynatrace-sdk/app-environment \
  @dynatrace-sdk/client-app-settings-v2 \
  @dynatrace-sdk/navigation \
  @dynatrace-sdk/shared-errors \
  @dynatrace/strato-components \
  @dynatrace/strato-design-tokens \
  @dynatrace/strato-icons \
  react \
  react-hook-form \
  react-intl
```

| Peer dependency                         | Required version       |
| --------------------------------------- | ---------------------- |
| `@dynatrace-sdk/app-environment`        | `>=1.1.4 < 2.x`        |
| `@dynatrace-sdk/client-app-settings-v2` | `>=1.1.0 < 2.x`        |
| `@dynatrace-sdk/navigation`             | `>=2.1.0 < 3.x`        |
| `@dynatrace-sdk/shared-errors`          | `^1.0.0`               |
| `@dynatrace/strato-components`          | `>=3.7.0 < 4.x`        |
| `@dynatrace/strato-design-tokens`       | `>=1.5.0 < 2.x`        |
| `@dynatrace/strato-icons`               | `>=2.3.0 < 3.x`        |
| `react`                                 | `^18.3.1 \|\| ^19.0.0` |
| `react-hook-form`                       | `^7.90.0`              |
| `react-intl`                            | `6.x \|\| 7.x`         |
