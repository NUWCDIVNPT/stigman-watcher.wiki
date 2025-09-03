# Configuration Options Reference

This page documents all configuration options for STIG Manager Watcher, organized by category for easier navigation.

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
| **Client Secret** | `--prompt` or N/A | `WATCHER_CLIENT_SECRET` | Client secret for authentication. `WATCHER_CLIENT_SECRET` must be set or `--prompt` used. |
| **Client Key** | `--client-key <path>` | `WATCHER_CLIENT_KEY` | Path to PEM private key for JWT auth |
| **Key Passphrase** | `--prompt` or N/A | `WATCHER_CLIENT_KEY_PASSPHRASE` | Private key passphrase if key is encrypted. If key is encrypted, `WATCHER_CLIENT_KEY_PASSPHRASE` must be set or `--prompt` used. |
| **Extra Scopes** | `--extra-scopes <scopes>` | `WATCHER_EXTRA_SCOPES` | Space separated OAuth2 scopes to request in addition to the default scopes. Will not be automatically prefixed with WATCHER_SCOPE_PREFIX value. |
| **Scope Prefix** | `--scope-prefix <string>` | `WATCHER_SCOPE_PREFIX` | String used as a prefix for stig-manager scopes when authenticating to the OIDC Provider |

## 📁 File Detection Options

Control how Watcher discovers and processes files:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Mode** | `--mode <mode>` | `WATCHER_MODE` | `events` | Detection strategy: `scan` or `events` [[Choosing Modes|Modes]] |
| **Add Existing** | `--add-existing` | `WATCHER_ADD_EXISTING` | `false` | Process existing files (events mode) |
| **One Shot** | `--one-shot` | N/A | `false` | Process once and exit |

### Scan Mode Specific:
| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Scan Interval** | `--scan-interval <ms>` | `WATCHER_SCAN_INTERVAL` | `300000` | Time between scans (60000-86400000ms) |
| **History File** | `--history-file <path>` | `WATCHER_HISTORY_FILE` | `false` | Track processed files |
| **History Write Interval** | `--history-write-interval <ms>` | `WATCHER_HISTORY_WRITE_INTERVAL` | `15000` | History sync frequency (10000-60000ms) |

### Events Mode Specific:
| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Event Polling** | `--event-polling` | `WATCHER_EVENT_POLLING` | `true` | Use polling (required for network shares) |
| **Stability Threshold** | `--stability-threshold <ms>` | `WATCHER_STABILITY_THRESHOLD` | `0` | Wait for file size stability (0-10000ms) |

## 🚀 Processing Options

Control how files are processed and posted:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Create Objects** | `--create-objects` | `WATCHER_CREATE_OBJECTS` | `true` | Auto-create Assets/STIG Assignments |
| **Cargo Size** | `--cargo-size <number>` | `WATCHER_CARGO_SIZE` | `25` | Maximum queue size that triggers processing (1-100) |
| **Cargo Delay** | `--cargo-delay <ms>` | `WATCHER_CARGO_DELAY` | `2000` | Milliseconds to delay processing the queue (2000-30000ms) |
| **Response Timeout** | `--response-timeout <ms>` | `WATCHER_RESPONSE_TIMEOUT` | `20000` | API timeout (5000-60000ms) |
| **Strict Revision Check** | `--strict-revision-check` | `WATCHER_STRICT_REVISION_CHECK` | `false` | Require exact STIG revision match |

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

## 🔧 Additional Options

Additional configuration for specific scenarios:

| Option | CLI Flag | Environment Variable | Default | Description |
|--------|----------|---------------------|---------|-------------|
| **Ignore Dot** | `--ignore-dot` | `WATCHER_IGNORE_DOT` | `true` | Ignore dotfiles |
| **Ignore Glob** | `--ignore-glob <patterns>` | `WATCHER_IGNORE_GLOBS` | N/A | Glob patterns to ignore |
| **Prompt** | `--prompt` | N/A | `false` | Interactive credential prompt |

## 📋 Common Configuration Examples

### Minimal Configuration (.env file)
```bash
# Required settings only
WATCHER_CLIENT_ID=my-watcher
WATCHER_CLIENT_SECRET=secret123
WATCHER_COLLECTION=1
WATCHER_API_BASE=https://stigman/api
WATCHER_AUTHORITY=https://keycloak/auth/realms/stigman
```

### Production Scanner (.env file)
```bash
# Complete production configuration
WATCHER_MODE=scan
WATCHER_SCAN_INTERVAL=600000
WATCHER_CLIENT_ID=prod-scanner
WATCHER_CLIENT_SECRET=${SECRET_FROM_VAULT}
WATCHER_COLLECTION=1
WATCHER_API_BASE=https://stigman.agency.mil/api
WATCHER_AUTHORITY=https://sso.agency.mil/auth/realms/stigman
WATCHER_PATH=/mnt/scan-results
WATCHER_HISTORY_FILE=/var/lib/watcher/history.txt
WATCHER_LOG_FILE=/var/log/watcher/stigman.log
WATCHER_LOG_FILE_LEVEL=info
WATCHER_CREATE_OBJECTS=1
WATCHER_CARGO_SIZE=50
WATCHER_CARGO_DELAY=10000
WATCHER_IGNORE_GLOBS=**/archive/**,**/temp/**
```

### Development/Testing
```bash
# Quick testing configuration
stigman-watcher \
  --mode events \
  --client-id test-watcher \
  --collection-id 99 \
  --path ./test-results \
  --api http://localhost:54000/api \
  --authority http://localhost:8080/auth/realms/stigman \
  --one-shot \
  --debug \
  --prompt
```

### CI/CD Pipeline
```bash
# Pipeline integration
WATCHER_MODE=events
WATCHER_ADD_EXISTING=0
WATCHER_CLIENT_ID=ci-watcher
WATCHER_CLIENT_KEY=/secrets/private.key
WATCHER_COLLECTION=5
WATCHER_API_BASE=https://stigman-dev/api
WATCHER_AUTHORITY=https://keycloak-dev/auth/realms/stigman
WATCHER_PATH=/pipeline/security-scans
WATCHER_CREATE_OBJECTS=1
WATCHER_CARGO_DELAY=2000
WATCHER_LOG_LEVEL=debug
```

### Network Share Monitoring
```bash
# Optimized for network shares
WATCHER_MODE=scan  # More reliable for network
WATCHER_SCAN_INTERVAL=900000  # 15 minutes
WATCHER_PATH=//fileserver/compliance
WATCHER_HISTORY_FILE=./network-history.txt
WATCHER_EVENT_POLLING=1  # If using events mode
WATCHER_STABILITY_THRESHOLD=5000  # Wait for writes
WATCHER_RESPONSE_TIMEOUT=30000  # Longer timeout
```

## 🎯 Configuration Best Practices

### Security
- Store secrets in environment variables or secure vaults, not in command-line
- Use `--prompt` for interactive password entry when testing
- Protect `.env` files with proper permissions (`chmod 600`)
- Use JWT authentication for production deployments

### Performance
- **High Volume:** Increase `WATCHER_CARGO_SIZE` and `WATCHER_CARGO_DELAY`
- **Low Latency:** Decrease `WATCHER_SCAN_INTERVAL` or use events mode
- **Network Shares:** Always use `WATCHER_EVENT_POLLING=1` with events mode
- **Large Trees:** Use scan mode with appropriate interval

### Reliability
- Always use `WATCHER_HISTORY_FILE` with scan mode
- Set `WATCHER_STABILITY_THRESHOLD` for network shares
- Enable `WATCHER_LOG_FILE` for troubleshooting
- Use `WATCHER_RESPONSE_TIMEOUT` appropriate for your network

## 📚 See Also

- [[Quick Start|Quick-Start]] - Get started quickly
- [[Choosing Modes|Modes]] - Decide between scan and events
- [[Examples|Examples]] - Real-world configurations
- [[Troubleshooting|Troubleshooting]] - Common issues and solutions