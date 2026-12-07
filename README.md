# Linux Health Check

A collection of Bash scripts for checking Linux system information, disk usage, and network connectivity.

## Requirements
- Linux (Ubuntu or WSL)
- Bash
- Standard utilities: `df`, `awk`, `getent`, `free`, `ping`, and `nc`

Install any missing utilities on Ubuntu/Debian:
```bash
sudo apt update && sudo apt install -y iputils-ping netcat-openbsd
```

## Setup
Clone the repository and make the scripts executable:
```bash
git clone [https://github.com/majortife/linux-health-check.git](https://github.com/majortife/linux-health-check.git)
cd linux-health-check
chmod +x system-info.sh disk-check.sh network-check.sh
```

## Usage

### 1. System Information (`system-info.sh`)
Displays basic host details including hostname, current user, date/time, OS and kernel version, uptime, CPU/memory usage, and current working directory:
```bash
./system-info.sh
```

### 2. Disk Usage Check (`disk-check.sh`)
Checks disk usage against a default threshold of `80%`, or a custom threshold (`1–100`) and target directory:
```bash
./disk-check.sh
./disk-check.sh 90
./disk-check.sh 75 /home
```

**Exit Codes:**
- `0` — Disk usage is below the threshold
- `1` — Disk usage reached/exceeded the threshold, or check failed
- `2` — Invalid input

### 3. Network Check (`network-check.sh`)
Resolves a hostname via `getent`, runs an ICMP ping, and optionally checks TCP port connectivity (`1–65535`) with a 3-second timeout:
```bash
./network-check.sh localhost
./network-check.sh localhost 22
./network-check.sh example.com 443
```
*(Note: A failed ping does not always mean a host is unreachable, as some networks block ICMP traffic.)*

**Exit Codes:**
- `0` — Hostname resolved and requested checks passed
- `1` — Network check failed
- `2` — Invalid input

## Logging
All script runs are logged with timestamps to:
```text
logs/operations.log
```
The `logs/` directory is created automatically if it does not already exist.

## Validation & Edge-Case Testing
Check syntax across all scripts:
```bash
bash -n system-info.sh disk-check.sh network-check.sh
```

Verify invalid input handling (all should return exit code `2`):
```bash
./disk-check.sh 0
./disk-check.sh 101
./network-check.sh
./network-check.sh localhost 0
./network-check.sh localhost 65536
```
