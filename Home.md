<p align="center">
  <img width="125" src="https://raw.githubusercontent.com/NUWCDIVNPT/stigman-watcher/main/icon.svg">
</p>
<h1 align="center"> STIG Manager Watcher </h1>

<a href="https://npmjs.org/package/stigman-watcher"><img src="https://img.shields.io/badge/npm-1.1.0-green"></a>

A [STIG Manager](https://github.com/nuwcdivnpt/stig-manager) CLI client that watches a path for test result files formatted as CKL or XCCDF and posts the results to a Collection.

The client is suitable for use as a service or daemon, as a scheduled task, in automated testing pipelines, or from the command line. Test result files discovered on the path and sub-paths are parsed and the parsed content is pushed to a timed cargo queue. If configured to do so, the queue worker creates new Assets as needed and updates STIG assignments. Reviews from the result files are then posted to the corresponding Asset.

## Requirements
- Node.js 14+ and npm
- Keycloak 11+ configured to issue tokens for the STIG Manager API.
- A Keycloak OpenID Connect client configured with a service account and appropriate scopes.
- [STIG Manager API](https://github.com/nuwcdivnpt/stig-manager) with a Collection grant of "Manage" for the client

See [[REQUIREMENTS|Requirements]] for guidance on how to configure Keycloak and STIG Manager.

## Installation

```
$ npm install --global stigman-watcher
```

## Usage

```
stigman-watcher [options]
```

## Options

Options can be set from the command line, from environment variables prefixed by `WATCHER_`, or from the contents of an `.env` file in the current directory.

The `--mode` option configures the strategy used by STIG Manager Watcher to discover files. See [[MODES|Modes]] for a discussion of the supported modes.

See [[OPTIONS|Options]] for a list of all options and what they accomplish. 

### Example
```
$ stigman-watcher \
  --mode events
  --client-id stigman-watcher \
  --collection-id 1 \
  --path /my/path/to/results \
  --authority https://keycloak-host/auth/realms/stigman \
  --api https://stigman-api/api
```
Unless `--one-shot` is provided, the utility remains active and watches for test result files under the given path. To stop execution, send the process the `SIGINT` signal. If running interactivey, you can type `Ctrl-C` to exit.

## Logging

The utility streams structured JSON logs to the console and/or to a specified logfile. The log related options are:
```
--log-level
--log-file
--log-file-level
--log-color
--silent
```

See [[LOGGING|Logging]] for documentation.
