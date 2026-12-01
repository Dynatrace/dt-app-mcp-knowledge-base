## What are connectors and connections?

A **connector** defines an integration type, for example GitHub or Jira Cloud, and specifies the fields a connection needs, such as URL, API token, or authentication method.

A **connection** is a specific, named instance of a connector, such as "My team's GitHub" or "Production Slack workspace". Users create a connection once and reuse it across workflows.

Dynatrace ships [built-in connectors](https://docs.dynatrace.com/docs/shortlink/workflows-actions) for common third-party services. If none of them match your integration, you can build your own with `@dynatrace/connectors-management`.

> **Note**
>
> Access control for connectors is managed separately. See [Access control](#access-control).
