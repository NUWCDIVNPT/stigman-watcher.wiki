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

## Filesystem events (`--mode events`)
This mode depends on the underlying operating system providing a way to be notified of filesystem changes under `--path`. This varies by OS:
|OS|Technique|
|---|---|
|Linux|`inotify`|
|OS X|`kqueue`|
|Solaris|event ports|
|Windows|`ReadDirectoryChangesW`|

### Advantages
- Very fast detection of added files (if well resourced, see Disadvantages)
- Will process the same filename across delete/add cycles

### Disadvantages
- Resource limits.
  - In Windows, ReadDirectryChangesW is hard-coded by Microsoft to monitor a maximum of 64 directories per thread. Node.js is single-threaded.
  - In Linux/OS X, larger tress can be monitored but OS resources need to be allocated.
- System utilization low-water mark is higher than `--mode scan`
- Will not process files added between executions

## Path scanning (`--mode scan`)
This mode scans the `--path` every`--scan-interval` milliseconds for files with extension `.ckl/b` or `.xml`. Each discovered file is passed to the parsing component, where it is processed asynchronously and potentially passed into the cargo queue.

### Advantages
- System utilization low-water mark is very low. Processor load is negligible between scans.
- Can scan very large trees
- Can process files added between executions while ignoring previously processed files, via `--history-file <file>`.

### Disadvantages
- Slower detection of added files
