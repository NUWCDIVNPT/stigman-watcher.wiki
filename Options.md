# Configuration Options Reference

This page documents all configuration options for STIG Manager Watcher, organized by category.

## Configuration Methods

Options can be set using any of these methods (in order of precedence):

1. **Command-line arguments:** `--option value`
2. **Environment variables:** `WATCHER_OPTION=value`
3. **.env file:** Place in current directory

### Example: Setting the API URL
```bash
# Method 1: Command-line
stigman-watcher --api https://stigman/api

# Method 2: Environment variable
export WATCHER_API_BASE=https://stigman/api
stigman-watcher

# Method 3: .env file
echo "WATCHER_API_BASE=https://stigman/api" >> .env
stigman-watcher
```

## 🔴 Required Options

These options MUST be configured for Watcher to function:

| Option | CLI Flag | Environment Variable | Description |
|--------|----------|---------------------|-------------|
| **API URL** | `--api <url>` | `WATCHER_API_BASE` | Base URL of STIG Manager API (e.g., `https://stigman/api`) |
| **Authority URL** | `--authority <url>` | `WATCHER_AUTHORITY` | OIDC provider URL ( Likely the same as `STIGMAN_CLIENT_OIDC_PROVIDER` specified for STIG Manager, e.g., `https://keycloak/auth/realms/stigman`) |
| **Client ID** | `--client-id <string>` | `WATCHER_CLIENT_ID` | OIDC client identifier |
| **Collection ID** | `-c, --collection-id <id>` | `WATCHER_COLLECTION` | Target Collection ID  |
| **Path** | `-p, --path <path>` | `WATCHER_PATH` | Directory to monitor (default: current directory) |


### Authentication (client secret or client key):
| Option | CLI Flag | Environment Variable | Description |
|--------|----------|----------------------|-------------|
| **Client Secret** | `--prompt` or N/A | `WATCHER_CLIENT_SECRET` | If using client secret (ie. password) for authentication, `WATCHER_CLIENT_SECRET` envvar must be set or `--prompt` used. |
| **Client Key** | `--client-key <path>` | `WATCHER_CLIENT_KEY` | Path to PEM private key for JWT auth |
| **Key Passphrase** | `--prompt` or N/A | `WATCHER_CLIENT_KEY_PASSPHRASE` | Private key passphrase if key is encrypted. If key is encrypted, `WATCHER_CLIENT_KEY_PASSPHRASE` must be set or `--prompt` used. |
| **Extra Scopes** | `--extra-scopes <scopes>` | `WATCHER_EXTRA_SCOPES` | Space separated OAuth2 scopes to request in addition to the default scopes. Will not be automatically prefixed with WATCHER_SCOPE_PREFIX value. |
| **Scope Prefix** | `--scope-prefix <string>` | `WATCHER_SCOPE_PREFIX` | String used as a prefix for stig-manager scopes when authenticating to the OIDC Provider. Not applied to `WATCHER_EXTRA_SCOPES`. |

## 📁 File Detection Options

Control how Watcher discovers and processes files:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Mode** | `--mode <mode>` | `WATCHER_MODE` | `events` | Detection strategy: `scan` or `events` [[Choosing Modes|Modes]] |
| **One Shot** | `--one-shot` | N/A | `false` | Process watched directory once and exit |
| **Ignore Dot** | `--ignore-dot` | `WATCHER_IGNORE_DOT` | `true` | Ignore dotfiles |
| **Ignore Glob** | `--ignore-glob [<patterns>]` | `WATCHER_IGNORE_GLOBS` | N/A | Comma-separated patterns describing file or directory glob(s) to ignore. Can be invoked multiple times.

### Scan Mode Specific:
| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **History File** | `--history-file <path>` | `WATCHER_HISTORY_FILE` | `false` | Track processed files. Each file processed by Watcher is recorded in this file, and the scanner will skip over files already listed. Files no longer in the "watched" directory are removed from the history file. |
| **History Write Interval** | `--history-write-interval <ms>` | `WATCHER_HISTORY_WRITE_INTERVAL` | `15000` | History sync frequency (10000-60000ms) |
| **Scan Interval** | `--scan-interval <ms>` | `WATCHER_SCAN_INTERVAL` | `300000` | Time between scans (60000-86400000ms) |

### Events Mode Specific:
| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Event Polling** | `--event-polling` | `WATCHER_EVENT_POLLING` | `true` | Use polling (required for network shares) |
| **Stability Threshold** | `--stability-threshold <ms>` | `WATCHER_STABILITY_THRESHOLD` | `0` | Wait for file size stability (0-10000ms) |
| **Add Existing** | `--add-existing` | `WATCHER_ADD_EXISTING` | `false` | Process existing files (events mode) |


## 🚀 Processing Options

Control how files are processed and posted:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Create Objects** | `--create-objects` | `WATCHER_CREATE_OBJECTS` | `true` | Auto-create Assets/STIG Assignments (Watcher user must have Manage or Owner grant in Collection) |
| **Cargo Size** | `--cargo-size <number>` | `WATCHER_CARGO_SIZE` | `25` | Maximum queue size that triggers processing (1-100) |
| **Cargo Delay** | `--cargo-delay <ms>` | `WATCHER_CARGO_DELAY` | `2000` | Milliseconds to delay processing the queue (2000-30000ms) |
| **Response Timeout** | `--response-timeout <ms>` | `WATCHER_RESPONSE_TIMEOUT` | `20000` | API timeout (5000-60000ms) **Note**: Watcher has the default behavior of attempting an API request up to 4 times.|
| **Retry Interval** | `--retry-interval <ms>` | `WATCHER_RETRY_INTERVAL` | `5000` | Interval in milliseconds between connectivity retry attempts when unable to reach Stig-Manager API or Authentication service. |
| **Retry Count** | `--retry-count <number>` | `WATCHER_RETRY_COUNT` | `5` | Maximum number of connectivity retry attempts when unable to reach Stig-Manager API or Authentication service. Use 0 to retry forever. |
| **Strict Revision Check** | `--strict-revision-check` | `WATCHER_STRICT_REVISION_CHECK` | `false` | Require exact STIG revision match |
| **One Shot** | `--one-shot` | N/A | `false` | Process watched directory once and exit |


## 📝 Logging Options

Configure logging output and verbosity:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Log Level** | `--log-level <level>` | `WATCHER_LOG_LEVEL` | `info` | Console log level¹ |
| **Log File** | `--log-file <path>` | `WATCHER_LOG_FILE` | `false` | Log file path |
| **Log File Level** | `--log-file-level <level>` | `WATCHER_LOG_FILE_LEVEL` | `verbose` | File log level¹ |
| **Log Color** | `--log-color` | N/A | `false` | Colorize console output |
| **Silent** | `-s, --silent` | N/A | `false` | Disable console output |
| **Debug** | `-d, --debug` | N/A | `false` | Shortcut for debug logging |

¹ **Log Levels:** `error`, `warn`, `info`, `http`, `verbose`, `debug`, `silly`

