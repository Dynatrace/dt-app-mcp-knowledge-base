## `dt-app` CLI requirements

To use the `dt-app` CLI, ensure your environment meets the following prerequisites.

### Software

- **NodeJS version 24** must be installed on your local machine. [Download the installer](https://nodejs.org/en/download) for your operating system.
- Access to a command line interface (for example, PowerShell, cmd, Linux terminal, macOS terminal) and the ability to execute scripts.

### Network access

- Access to the following URLs:
  - [https://dt-cdn.net/](https://dt-cdn.net/)
  - [https://registry.npmjs.org/](https://registry.npmjs.org/)
  - [https://github.com/](https://github.com/), to read app templates
- Access to your desired Dynatrace environment.
- Access to `localhost`.

### Local ports

| Port      | Purpose                                                                                  | Configurable                                                           |
| --------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------- |
| 3000-3005 | Local app development.                                                                   | Yes, you can alternatively configure a [custom port](#server-options). |
| 30000     | Local app function execution.                                                            | No                                                                     |
| 5343      | SSO authentication process. If the port is unavailable, the toolkit tries the next port. | No                                                                     |

### File system

- Read/write access to the directory where your app is located.
