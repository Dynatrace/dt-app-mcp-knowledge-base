### Credentials

A set of credentials for synthetic monitors.

The actual set of fields depends on the type of credentials. Find the list of actual objects in the description of the **type** field or see [Credential vault API - JSON models](https://dt-url.net/2sa3sen).

| Name                     | Type                                                                                                                                                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| allowContextlessRequests | boolean                                                                                                                                                  | Allow ad-hoc functions to access the credential details (requires the APP_ENGINE scope).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| allowedEntities          | Array\<[CredentialAccessData](#credentialaccessdata)>                                                                                                    | The set of entities allowed to use the credential.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| description              | string                                                                                                                                                   | A short description of the credentials set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| id                       | string                                                                                                                                                   | The ID of the credentials set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| name (required)          | string                                                                                                                                                   | The name of the credentials set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ownerAccessOnly          | boolean                                                                                                                                                  | The credentials set is available to every user (`false`) or to owner only (`true`).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ~~scope~~**DEPRECATED**  | "EXTENSION" \| "SYNTHETIC" \| "APP_ENGINE" \| "EXTENSION_AUTHENTICATION"                                                                               | Deprecated, use `scopes` instead. Ignored if `scopes` is set.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| scopes (required)        | Array\<"EXTENSION" \| "SYNTHETIC" \| "APP_ENGINE" \| "EXTENSION_AUTHENTICATION">                                                                       | The set of scopes of the credentials set. Supported scopes per credential type: * `CERTIFICATE`
   ->&#x20;
  `SYNTHETIC`
  ,&#x20;
  `APP_ENGINE`
* `PUBLIC_CERTIFICATE`
   ->&#x20;
  `EXTENSION`
  ,&#x20;
  `APP_ENGINE`
* `USERNAME_PASSWORD`
   ->&#x20;
  `SYNTHETIC`
  ,&#x20;
  `EXTENSION_AUTHENTICATION`
  ,&#x20;
  `APP_ENGINE`
* `TOKEN`
   ->&#x20;
  `SYNTHETIC`
  ,&#x20;
  `EXTENSION_AUTHENTICATION`
  ,&#x20;
  `APP_ENGINE`
* `SNMPV3`
   ->&#x20;
  `EXTENSION_AUTHENTICATION` Limitations: `CredentialsScope.APP_ENGINE` is only available on the new Dynatrace SaaS platform - it's not available on managed or non-Grail SaaS environments. |
| type (required)          | "CERTIFICATE" \| "PUBLIC_CERTIFICATE" \| "TOKEN" \| "USERNAME_PASSWORD" \| "AWS_MONITORING_KEY_BASED" \| "AWS_MONITORING_ROLE_BASED" \| "SNMPV3" | Defines the actual set of fields depending on the value. See one of the following objects: * `CERTIFICATE`
   -> CertificateCredentials
* `PUBLIC_CERTIFICATE`
   -> PublicCertificateCredentials
* `USERNAME_PASSWORD`
   -> UserPasswordCredentials
* `TOKEN`
   -> TokenCredentials
* `SNMPV3`
   -> SNMPV3Credentials
* `AWS_MONITORING_KEY_BASED`
   -> AWSKeyBasedCredentialsDto
* `AWS_MONITORING_ROLE_BASED`
   -> AWSRoleBasedCredentials                                                                                                                                                                                                                   |
