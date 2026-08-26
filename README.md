# log-archive-tool

CLI tool that compresses a log directory into a timestamped `.tar.gz` archive
and records each run. Useful for clearing old logs while keeping a compressed
copy for later reference.

## Usage

```bash
log-archive <log-directory>
```

Example:

```bash
./log-archive /var/log
```

Archives are written to `./archived-logs` by default:

```text
archived-logs/
├── archive.log
└── logs_archive_20240816_100648.tar.gz
```

Override the destination with `ARCHIVE_DIR`:

```bash
ARCHIVE_DIR=/backup/logs ./log-archive /var/log
```

## What it does

1. Accepts a log directory as a required argument
2. Creates a `tar.gz` named `logs_archive_YYYYMMDD_HHMMSS.tar.gz`
3. Stores the archive in `./archived-logs` (or `ARCHIVE_DIR`)
4. Appends the date and time of the run to `archive.log`

## Install

```bash
chmod +x log-archive
sudo ln -s "$(pwd)/log-archive" /usr/local/bin/log-archive
```

Then run from anywhere:

```bash
log-archive /var/log
```

## Schedule with cron

Archive nightly at 2:00 AM:

```cron
0 2 * * * /usr/local/bin/log-archive /var/log
```

## Requirements

- Bash
- `tar`, `find`, `du`, `date` (standard on most Unix systems)

## Road Map Project URL 
https://roadmap.sh/projects/log-archive-tool