## Get started

Once you meet the [requirements](#dt-app-cli-requirements), you can go from an empty folder to a deployed app with three commands. Run them from your terminal, without the need of a global installation.

1. Create a new Dynatrace app from a template. The toolkit prompts you for the app name and template, then generates the project and installs its dependencies:

   ```bash
   npx dt-app create
   ```

2. From the new app's directory, start the development server. It serves your app locally and refreshes it with hot replacement whenever you save, so you can see your changes running against your Dynatrace environment:

   ```bash
   npx dt-app dev
   ```

3. When you're happy with the result, deploy your app. The toolkit builds the app and deploys it to your Dynatrace environment:

   ```bash
   npx dt-app deploy
   ```

> **Tip**
>
> For all commands and options, see the [`dt-app` CLI reference](https://developer.dynatrace.com/develop/app-toolkit/dt-app-cli/dt-app-commands.md).
