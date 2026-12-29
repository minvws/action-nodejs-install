# Node.js Install GitHub Action

This repository provides a reusable GitHub Action for installing the dependencies of a JavaScript project that uses
Node.js. It sets up Node.js with npm caching (using `actions/setup-node`), optionally runs `npm audit`, and installs
the dependencies with `npm ci --ignore-scripts`.

## Installation

### Requirements

- The repository must be checked out in an earlier step (for example with `actions/checkout`).
- A `package-lock.json` in the repository, as dependencies are installed with `npm ci` and cached by npm.
- Optionally a read-only token (for example `secrets.READONLY_TOKEN`) for fetching Node.js and npm packages.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-nodejs-install@v1
```

## Configuration

The action has the following inputs:

| Name                | Required | Default   | Description                                                                                                                    |
| ------------------- | -------- | --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `registry-url`      | no       | `''`      | Registry URL to setup up for auth. Passed on to `actions/setup-node`.                                                          |
| `audit-level`       | no       | `'high'`  | The npm audit level. Options: `info`, `low`, `moderate`, `high`, `critical`, `none`.                                           |
| `node-version`      | no       |           | Version Spec of the version to use. Examples: `12.x`, `10.15.1`, `>=10.15.0`.                                                  |
| `node-version-file` | no       |           | File containing the version Spec of the version to use. Examples: `package.json`, `.nvmrc`, `.node-version`, `.tool-versions`. |
| `readonly-token`    | no       |           | A GitHub or Node.js token (read-only) which will be used for fetching Node.js and npm packages.                                |
| `run-npm-audit`     | no       | `'false'` | Run the npm audit script. Options: `true`, `false`.                                                                            |

Note: If `node-version` and `node-version-file` both are provided the action will use the version from `node-version`.

## Usage

To use the action, add it to a workflow in your repository:

```yaml
name: Build Node.js project

on:
  workflow_dispatch:
  pull_request:
  push:
    branches:
      - main

jobs:
  build-nodejs:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Install dependencies
        uses: minvws/action-nodejs-install@v1
        with:
          readonly-token: ${{ secrets.READONLY_TOKEN }}
          audit-level: <audit-level>
          node-version: '20.x'
          run-npm-audit: 'true'
```

Replace `<audit-level>` with the audit-level you want to use. For example `info|low|moderate|high|critical|none`.

In this basic example, the workflow is executed automatically on push to the `main` branch and on any pull request.
And thanks to the `workflow_dispatch` trigger it can also be executed manually from the repository's Actions tab.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-nodejs-install).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
