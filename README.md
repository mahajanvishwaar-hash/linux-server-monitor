# Linux Server Monitoring Project

## About
A Bash script that monitors basic Linux server health.

## Features
- Displays current username.
- Shows system uptime.
- Displays disk usage.
- Displays memory usage.
- Checks disk usage and gives alerts.
- Checks memory usage and gives alerts.
- Records monitoring reports in a log file.
- Adds the date and time to each report.

## Alert Threshold
The project uses 80% as the alert threshold for disk and memory usage.

## How to Run

1. Open the project directory.
2. Make the script executable:

   chmod +x server-monitor

3. Run the script:

   ./server-monitor

## Save Output to Log

```bash
./server-monitor >> logs/monitor.log 2>&1
