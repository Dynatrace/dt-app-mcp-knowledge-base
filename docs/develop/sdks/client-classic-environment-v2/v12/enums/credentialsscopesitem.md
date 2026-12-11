### ~~CredentialsScopesItem~~

> ⚠️ **Deprecated**
> Use literal values.

The set of scopes of the credentials set.

Supported scopes per credential type:

- `CERTIFICATE` -> `SYNTHETIC`, `APP_ENGINE`
- `PUBLIC_CERTIFICATE` -> `EXTENSION`, `APP_ENGINE`
- `USERNAME_PASSWORD` -> `SYNTHETIC`, `EXTENSION_AUTHENTICATION`, `APP_ENGINE`
- `TOKEN` -> `SYNTHETIC`, `EXTENSION_AUTHENTICATION`, `APP_ENGINE`
- `SNMPV3` -> `EXTENSION_AUTHENTICATION`

Limitations: `CredentialsScope.APP_ENGINE` is only available on the new Dynatrace SaaS platform - it's not available on managed or non-Grail SaaS environments.

#### Enum keys

`AppEngine` | `Extension` | `ExtensionAuthentication` | `Synthetic`
