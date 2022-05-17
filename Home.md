<p align="center">
  <img width="125" src="https://raw.githubusercontent.com/NUWCDIVNPT/stigman-watcher/main/icon.svg">
</p>
<h1 align="center"> STIG Manager Watcher </h1>

<a href="https://npmjs.org/package/stigman-watcher"><img src="https://img.shields.io/badge/npm-1.2.2-green"></a>

A [STIG Manager](https://github.com/nuwcdivnpt/stig-manager) CLI client that watches a path for test result files formatted as CKL or XCCDF and posts the results to a Collection.

The client is suitable for use as a service or daemon, as a scheduled task, in automated testing pipelines, or from the command line. Test result files discovered on the path and sub-paths are parsed and the parsed content is pushed to a timed cargo queue. If configured to do so, the queue worker creates new Assets as needed and updates STIG assignments. Reviews from the result files are then posted to the corresponding Asset.

### Behavior Defined by STIG Manager API Collection Settings
STIGMan Watcher fetches the Collection settings and it's own User information from the STIG Manager instance it is posting to, and adjusts its behavior accordingly. 

- Where possible, STIGMan Watcher will use the Collection settings that specify requirements for Reviews to ensure it posts Reviews that will not be rejected. 
- Watcher can automatically mark Reviews as Accepted if those statuses are being used in the Collection and it's user has the proper Grant.
- STIGMan Watcher complies with the Import Options specified in the Collection. If Import Options are not specified, it will use the same default behaviors that the UI uses. For more information on this behavior, check the [STIG Manager Documentation.](https://stig-manager.readthedocs.io/en/latest/user-guide/user-guide.html#collection-settings-tab) 

## Requirements
- Node.js 14+ and npm
- Keycloak 11+ configured to issue tokens for the STIG Manager API.
- A Keycloak OpenID Connect client configured with a service account and appropriate scopes.
- [STIG Manager API](https://github.com/nuwcdivnpt/stig-manager) with a Collection grant of "Manage" for the client
- (Recommended) Appropriate Collection Import Options configured for each Collection that Watcher posts Reviews to. 

See [[Requirements and Configuration|Requirements-and-Configuration]] for additional guidance on how to configure Keycloak and STIG Manager.

## Installation and Deployment Options
Watcher is available as Windows or Linux binaries, as an npm module, or can be run from source as a NodeJS app.
For best results, you may find it useful to configure a Service Manager to run STIGMan Watcher, so that it can continually monitor the directory you specify, collect its logs, etc. 

To install the npm module:
```
$ npm install --global stigman-watcher
```

### Usage
If running from the command line, simply run the npm module or executable with the appropriate options. 

```
stigman-watcher [options]
```

## Options

Options can be set from the command line, from environment variables prefixed by `WATCHER_`, or from the contents of an `.env` file in the current directory.

The `--mode` option configures the strategy used by STIG Manager Watcher to discover files. See [[MODES|Modes]] for a discussion of the supported modes.

### Key Configuration Options
STIGMan Watcher has many configuration options, but most deployments will find it useful to specify at least the following:
- mode - Should Watcher periodically scan the directory, or monitor it for events? See [[MODES|Modes]] for more info
- client-id - How Watcher will identify itself to Keycloak and the STIGMan API
- collection-id - The ID of the Collection to post Reviews to.
- path - The path to the directory Watcher will monitor for new results files.
- authority - Keycloak 
- api - The location of the STIGManager API that Watcher will post results to.
- history-file - A text file containing a record of the files Watcher has already imported. If not specified, Watcher may re-import files. 
- log-file - Where to store Watcher's comprehensive log file. 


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
