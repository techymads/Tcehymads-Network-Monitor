# TechyMads Network Monitor

A local Windows application that monitors Internet usage per application and Windows service using high-performance ETW (Event Tracing for Windows).

## Features
- **Accurate Attribution**: Tracks network usage down to the process and Windows service level.
- **Efficient Logging**: Uses SQLite with WAL mode for lightweight, persistent history.
- **Privacy First**: Everything runs locally. No data leaves your machine.
- **Background Service**: The monitoring engine runs as a Windows Service, ensuring no gaps in tracking.
- **User Interface**: A simple WPF UI (runs un-elevated) that shows real-time and historical usage.

## Installation
Run the provided `TechyMadsNetworkMonitorSetup.exe` installer.
It will install the background service and launch the UI.

## Uninstallation
Uninstall via Windows Settings -> Apps.
You will be prompted to either keep or delete your historical network usage data.

## Architecture
- **TechyMads.NetworkMonitor.Service**: Elevated Windows service running the ETW kernel trace.
- **TechyMads.NetworkMonitor.UI**: Standard user privileges UI showing dashboard and reports.
- **SQLite Database**: Located at `C:\ProgramData\TechyMads\NetworkMonitor\usage.db`.

## Development
To build from source:
1. `dotnet build src/TechyMads.NetworkMonitor.sln`
2. Run the `Service` project as Administrator to capture traffic.
3. Run the `UI` project to view the dashboard.
