# TechyMads Network Monitor

A free Windows application that monitors Internet usage per application and Windows service using high-performance ETW (Event Tracing for Windows).

## Features

- **Accurate Attribution**: Tracks network usage down to the process and Windows service level.
- **Real-Time Monitoring**: See new network activity as it happens.
- **Usage History**: Review your network usage for today, yesterday, the last 24 hours, the last 7 days, and the current or previous month.
- **Per-Application Usage**: See exactly which applications are consuming your bandwidth.
- **Download & Upload Tracking**: View Download, Upload, and Total usage separately.
- **Privacy First**: Everything runs locally. No usage data is sent to external servers.
- **Background Service**: The monitoring engine runs as a Windows Service in the background.
- **Lightweight UI**: A modern Windows interface designed to stay out of your way.

## Installation

1. Download the latest installer:

   **[Download TechyMads Network Monitor](https://www.mediafire.com/file/kdibdgiqz8u573m/TechyMadsNetworkMonitorSetup_new.exe/file)**

2. Run `TechyMadsNetworkMonitorSetup.exe`.
3. Follow the installation wizard.
4. The background monitoring service will be installed automatically.
5. The Network Monitor will launch after installation.

> **Windows may ask for Administrator permission during installation. This is required to install the background monitoring service.**

## Uninstallation

Uninstall **TechyMads Network Monitor** from:

**Windows Settings → Apps → Installed apps**

During uninstallation, you can choose whether to:

- Keep your historical network usage data.
- Delete your historical network usage data permanently.

## How It Works

TechyMads Network Monitor runs a background Windows Service that monitors network activity and attributes traffic to applications and Windows services.

The desktop application displays this information in an easy-to-understand dashboard, including:

- Download usage
- Upload usage
- Total network usage
- Top consuming applications
- Service-level attribution when available
- Historical usage
- Real-time updates

All monitoring and historical data processing happens locally on your Windows PC.

## Data & Privacy

Your network usage history is stored locally on your computer.

The application does not send your network usage data to TechyMads or any external server.

The local database is stored at:

`C:\ProgramData\TechyMads\NetworkMonitor\usage.db`

## System Requirements

- Windows 10 or Windows 11
- 64-bit Windows (`x64`)
- Administrator permission is required during installation.

## Download

**[Download the latest version](https://www.mediafire.com/file/kdibdgiqz8u573m/TechyMadsNetworkMonitorSetup_new.exe/file)**

---

**TechyMads Network Monitor**

Developed by **TechyMads**.
