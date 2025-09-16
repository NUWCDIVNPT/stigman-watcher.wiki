<p align="center">
  <img width="125" src="https://raw.githubusercontent.com/NUWCDIVNPT/stigman-watcher/main/icon.svg">
</p>
<h1 align="center"> STIG Manager Watcher </h1>

<a href="https://www.npmjs.com/package/@nuwcdivnpt/stigman-watcher"><img src="https://img.shields.io/npm/v/@nuwcdivnpt/stigman-watcher"></a>

A [STIG Manager](https://github.com/nuwcdivnpt/stig-manager) command line client that watches a directory for test result files formatted as CKL/B or XCCDF and posts the results to a STIG Manager Collection.  If configured to do so, the Watcher creates new Assets as needed and updates STIG assignments. Reviews from the result files are then posted to the corresponding Asset. 

STIGMan Watcher is suitable for use as a service or daemon, as a scheduled task, in automated testing pipelines, or from the command line. For service management, consider using [systemd](https://systemd.io/) on Linux/Unix systems, a Windows service wrapper utility, or [PM2](https://www.npmjs.com/package/pm2) for Node.js process management.


## How It Works

STIGMan Watcher monitors one directory (and its subdirectories) and imports checklist results into one specific STIG Manager Collection. If imports are required for more than one Collection, simply run multiple instances of Watcher, each configured for a different directory and Collection.

1. Watcher monitors a directory for new CKL/B and XCCDF files in one of two [[MODES|Modes]]
2. Files are parsed and validated
3. If configured to do so, new Assets and STIG Assignments are created as needed
4. Reviews are posted to your STIG Manager Collection
5. Processed files are tracked (in scan mode) to avoid re-importing results
6. Watcher continues monitoring for new files or exits if run with `--one-shot`

STIGMan Watcher complies with the Import Options specified in the Collection. If Import Options are not specified, it will use the same default behaviors that the UI uses. For more information on this behavior, check the [STIG Manager Documentation.](https://stig-manager.readthedocs.io/en/latest/user-guide/user-guide.html#collection-settings-tab) 

## Requirements

- Node.js 20+ (if running from source or via npm)
- [STIG Manager API](https://github.com/nuwcdivnpt/stig-manager) instance
- STIGMan User profile with a "Manage" grant to the target Collections
- The Collection ID that Watcher will post to (Found in STIG Manager UI)
- An OIDC Provider (e.g., Keycloak) supporting Client Credentials flow which issues tokens scoped for the STIG Manager API.
- Credentials for the OIDC Provider configured for the STIG Manager API (Client ID and either Client Secret or Client Certificate)
- Directory containing CKL/B or XCCDF files to import

If the API is behind a proxy with HTTPS, set [`NODE_EXTRA_CA_CERTS`](https://nodejs.org/api/cli.html#node_extra_ca_certsfile) to point to your CA certificates. Note this is a Node setting, not a Watcher configuration option, so it should be set before running Watcher.

See [[Requirements and Configuration|Requirements-and-Configuration]] for more details.

## Configuration

[[OPTIONS|Options]]  can be set from the command line, from environment variables prefixed by `WATCHER_`, or from the contents of an `.env` file in the same directory as Watcher.
The `--mode` option configures the strategy used by STIG Manager Watcher to discover files. See [[MODES|Modes]] for a discussion of the supported modes.

### Key Configuration Options
STIGMan Watcher has many configuration options, but most deployments will find it useful to specify at least the following:
- `--api` - The location of the STIGManager API that Watcher will post results to.
- `--authority` - OIDC provider URL (Likely the same as `STIGMAN_CLIENT_OIDC_PROVIDER` specified for STIG Manager)
- `--client-id` - How Watcher will identify itself to the OIDC Provider and the STIGMan API
- `--client-key` - Path to Watcher's PEM-encoded client key. (If using certificate to authenticate)
- `--collection-id` - Target Collection ID
- `--history-file` - A text file containing a record of the files Watcher has already imported. If not specified, Watcher may re-import files (`scan` mode only).
- `--log-file` - Where to store Watcher's log file.
- `--mode` - Should Watcher periodically scan the directory, or monitor it for events? See [[MODES|Modes]] for more info
- `--path` - The path to the directory Watcher will monitor for new results files.

Use `--prompt` to have Watcher prompt you for the client secret or private key passphrase (if encrypted) at runtime. Alternatively, set the appropriate `WATCHER_CLIENT_SECRET` or `WATCHER_CLIENT_KEY_PASSPHRASE` in your environment or your `.env` file.

See [[Options]] for all configuration options and [[Modes]] for choosing between scan and events mode.
See [[Requirements and Configuration|Requirements-and-Configuration]] for more details.

## Install and Run Watcher

You can run Watcher using one of these methods:

### Pre-built Binary
Download from [Releases](https://github.com/NUWCDIVNPT/stigman-watcher/releases) and extract.

#### Copy a Release binary to a destination of your choice and execute
```
$ ./stigman-watcher-linuxstatic [options]
```
or
```
C:/> stigman-watcher-win.exe [options]
``` 
### Install globally via NPM and run the module 
```
$ npm install --global stigman-watcher
$ stigman-watcher [options]
```

### Clone this repo and run the source code
```
$ git clone https://github.com/NUWCDIVNPT/stigman-watcher.git
$ node index.js [options]
```

### Run as Scheduled Task
For periodic imports, use the `--one-shot` option with a scheduler like cron (Linux) or Task Scheduler (Windows). This flag directs Watcher to process all current files and exit immediately. Configure your scheduler to run Watcher at your desired interval (e.g., every hour, daily). In scan mode with `--history-file`, Watcher will only process new files since the last run. See [[Modes|Modes]] for details on using scan mode or events mode in this way.

**Important:** Always use `--one-shot` for scheduled tasks to ensure Watcher exits after processing.



## Example
```
$ stigman-watcher \
  --mode events
  --client-id stigman-watcher \
  --client-id stigman-watcher \
  --collection-id 1 \
  --path /my/path/to/results \
  --authority https://keycloak-host/auth/realms/stigman \
  --api https://stigman-api/api \
  --log-file ./watcher.log \
  --history-file ./history.txt \
  --prompt
```

Unless `--one-shot` is provided, the utility remains active and watches for test result files under the given path. To stop execution, send the process the `SIGINT` signal. If running interactivey, you can type `Ctrl-C` to exit.


## Logging

The utility streams structured JSON logs to the console and/or to a specified logfile. The log related options are:
- `--log-level` - Console log level (error, warn, info, debug)
- `--log-file` - Path to log file
- `--log-file-level` - Log level for file output
- `--silent` - Suppress console output


