# waitfor - Wait for Conditions

Wait for ports, files, URLs, or processes before continuing. Essential for automation scripts.

## Quick Reference

| Command | Example | Purpose |
|---------|---------|---------|
| `waitfor port <port>` | `waitfor port 8080` | Wait for port to open |
| `waitfor port <port> --closed` | `waitfor port 8080 --closed` | Wait for port to close |
| `waitfor file <path>` | `waitfor file /tmp/ready` | Wait for file to exist |
| `waitfor file <path> --gone` | `waitfor file app.pid --gone` | Wait for file to be deleted |
| `waitfor file <path> --contains X` | `waitfor file app.log --contains "Started"` | Wait for content |
| `waitfor url <url>` | `waitfor url http://localhost/health` | Wait for URL to respond 2xx |
| `waitfor url <url> --status N` | `waitfor url http://api/status --status 200` | Wait for specific status |
| `waitfor process <name>` | `waitfor process nginx` | Wait for process to start |
| `waitfor process <name> --gone` | `waitfor process nginx --gone` | Wait for process to stop |
| `waitfor command "<cmd>"` | `waitfor command "pg_isready"` | Wait for command to exit 0 |
| `waitfor tcp <host> <port>` | `waitfor tcp db.example.com 5432` | Wait for remote TCP |

## Common Options

| Flag | Description | Default |
|------|-------------|---------|
| `-t, --timeout` | Seconds before giving up (0=forever) | 30 |
| `-i, --interval` | Seconds between checks | 1-2 |
| `-q, --quiet` | No output | off |
| `--json` | JSON output | off |

## Exit Codes

- `0` = condition met
- `1` = timeout / failed

## JSON Output Format

```json
{
  "success": true,
  "condition": "port 8080 on localhost to be open",
  "elapsed_seconds": 2.5,
  "attempts": 3
}
```

On failure:
```json
{
  "success": false,
  "condition": "port 8080 on localhost to be open",
  "elapsed_seconds": 30.0,
  "attempts": 30,
  "error": "Timeout after 30s"
}
```

## Common Patterns

### Wait for service stack
```bash
waitfor port 5432 -t 60 && waitfor port 6379 -t 30 && waitfor url http://localhost:8080/health
```

### Wait with longer timeout
```bash
waitfor url http://slow-service/ready -t 120 -i 5
```

### Silent wait (scripts)
```bash
waitfor port 3000 -q || exit 1
```

### Check and parse JSON
```bash
result=$(waitfor port 8080 --json)
if echo "$result" | jq -e '.success' > /dev/null; then
    echo "Ready after $(echo $result | jq '.elapsed_seconds')s"
fi
```

## Prerequisites

- Python 3.8+
- No external dependencies (uses stdlib + click)

## Installation

```bash
pip install waitfor-cli
```
