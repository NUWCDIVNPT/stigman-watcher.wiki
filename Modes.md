# File Detection Modes

STIG Manager Watcher offers two file detection strategies, plus a one-shot option for single-run imports.

## One-Shot Mode

The `--one-shot` option processes existing files once and exits. This is useful for:
- Testing your configuration
- Importing a batch of existing files
- Scheduled tasks that run periodically

When using `--one-shot`, your other settings are considered (ie. environment variables, `.env` file, or command line options):
- If configured for events mode, Watcher will import existing files. 
- If configured for scan mode, performs one scan and processess all files that are NOT listed in history file. Updates history file with any files it imports.
- The process exits after processing the queue

## Continuous Monitoring Modes

For continuous monitoring, choose between scan and events mode based on your requirements.


## Mode Comparison

| Aspect | SCAN Mode | EVENTS Mode |
|--------|-----------|-------------|
| **Detection Speed** | Every X minutes | Instant (<1 sec) |
| **CPU Usage** | Low (spikes during scan) | Constant (moderate) |
| **Memory Usage** | Low | Moderate to High |
| **Network Shares** | ✅ Excellent | ⚠️ Requires polling |
| **Large Directories** | ✅ Excellent | ❌ Resource limits |
| **History Tracking** | ✅ Built-in | ❌ Not available |
| **Reliability** | ✅ Very High | ⚠️ Can miss events |
| **Recommended For** | Most deployments | Real-time requirements |

## Scan Mode (`--mode scan`)

### How It Works
Periodically scans the directory tree for CKL/XCCDF files based on `--scan-interval`.

### Configuration Example
```bash
WATCHER_MODE=scan
WATCHER_SCAN_INTERVAL=300000  # 5 minutes
WATCHER_HISTORY_FILE=./history.txt
WATCHER_PATH=/network/share/results
```

### Best For
- 📁 Network shares and mounted drives
- 🏢 Large directory structures (>1000 folders)
- 🔄 Catching up on existing files
- 💾 Low resource environments
- 🔒 Maximum reliability requirements

### Real-World Example
```bash
# Production scanner monitoring network share
stigman-watcher \
  --mode scan \
  --scan-interval 600000 \  # 10 minutes
  --path //fileserver/compliance/results \
  --history-file /var/lib/watcher/processed.txt \
  --cargo-delay 10000 \  # Batch for efficiency
  --log-file /var/log/watcher.log
```

## Events Mode (`--mode events`)

### How It Works
Uses OS-level file system notifications for instant detection:

| OS | Technology | Limitations |
|----|------------|-------------|
| **Linux** | `inotify` | Requires kernel resources |
| **macOS** | `kqueue` | Limited file descriptors |
| **Windows** | `ReadDirectoryChangesW` | Max 64 directories |
| **Solaris** | Event ports | Platform specific |

### Configuration Example
```bash
WATCHER_MODE=events
WATCHER_ADD_EXISTING=1  # Process existing files
WATCHER_EVENT_POLLING=0  # Disable for local files
WATCHER_STABILITY_THRESHOLD=1000  # Wait for file completion
```

### Best For
- ⚡ Real-time detection requirements
- 🚀 CI/CD pipeline integration
- 📂 Small, local directory structures
- 🔔 Immediate alerting needs

### Real-World Example
```bash
# CI/CD pipeline watcher for immediate processing
stigman-watcher \
  --mode events \
  --path /pipeline/output \
  --add-existing false \  # Only new files
  --cargo-delay 2000 \  # Quick processing
  --stability-threshold 500 \  # Fast local files
  --log-level debug
```

## Special Considerations

### Network Shares
```bash
# SCAN mode (recommended)
--mode scan
--scan-interval 300000

# EVENTS mode (if required)
--mode events
--event-polling true  # Required for network files
--stability-threshold 5000  # Wait for network writes
```

### Windows Limitations
```bash
# For >64 directories, must use SCAN
WATCHER_MODE=scan  # Events mode will fail

# For <64 directories, either works
WATCHER_MODE=events  # If real-time needed
```

## See Also

- [[Configuration Options|Options]] - Full option reference
- [[Examples|Examples]] - Real-world deployments
- [[Troubleshooting|Troubleshooting]] - Common issues
