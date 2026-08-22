# TechyMads Network Monitor — What's New

Welcome to the latest updates of **TechyMads Network Monitor**.

This page highlights the improvements users can see and benefit from, without the technical development details.

---

## 🚀 Phase 8.6 — Reliability & Reset Improvements

### 🧹 Improved Reset
- Added a **Reset Usage Data** option.
- Reset now safely handles the application's background services and network database.
- Improved error messages when Windows is using the data file.

### 🛡️ Firewall Control Improvements
- Improved the reliability of **Block / Unblock Internet Access**.
- Added better handling for Windows permissions and UAC.
- Improved recovery when a firewall rule becomes out of sync.

### 📦 Better Installation
- Improved packaging of all required components.
- The application now includes the required components for firewall controls.
- Improved compatibility between Debug, Release, and installed versions.

---

## 🌐 Phase 8.5 — Smarter Network Monitoring

### 📶 Active Network Detection
The monitor can now identify the network connection currently being used, such as:

- Wi-Fi
- Ethernet
- Other available network connections

The dashboard can show the **active network name** instead of simply displaying an unknown network.

### 🏠 Local vs Internet Traffic
Network traffic can now be classified more intelligently:

- **Internet traffic** — traffic going outside the local network.
- **Local traffic** — traffic between devices on the same network.
- **Unknown traffic** — traffic that cannot be classified reliably.

This helps prevent local file transfers, such as copying files to a NAS or local server, from being confused with Internet usage.

### 📊 More Reliable Monitoring
Network classification is now separated from the core traffic accounting, making the monitor more resilient when network information is temporarily unavailable.

---

## 🎛️ Phase 7 — Application Control

### 🚫 Block Internet Access
You can now block Internet access for individual applications.

Right-click an application and choose:

**Block Internet Access**

The application uses Windows Firewall to enforce the block.

### 🔓 Unblock Applications
Blocked applications can be restored at any time using:

**Unblock Internet Access**

### 👁️ Ignore Applications
You can ignore applications that you don't want included in your usage lists.

This is useful for:

- Local tools
- Background utilities
- Applications that generate traffic you don't care about

### 📂 Open File Location
You can open the location of an application's executable directly from the monitor.

### 📋 Application Control Center
A dedicated **Control** section was added for managing:

- Blocked applications
- Ignored applications
- Application status
- Firewall-related actions

### 🔄 Reset Controls
Added a reset option for application-control settings and firewall rules created by TechyMads Network Monitor.

---

## 🧭 Phase 7.5 — Application Classification

### 🖥️ Application Identification
Applications are now identified using their actual executable information whenever Windows makes that information available.

This improves:

- Application icons
- File locations
- Blocking accuracy
- Application management

### 💾 Local / External Indicators
Applications can now be identified as:

**LOCAL**
- Installed on a local drive.

**EXTERNAL**
- Located on a network, removable, or other external location.

**UNKNOWN**
- Windows could not reliably determine the location.

### 🖼️ Improved Application Icons
Application icons are loaded from the actual executable when available.

---

## 🔧 Phase 7A — Better Application Information

The monitor was improved to carry reliable executable information through the application.

This makes features such as:

- Open File Location
- Application icons
- Block / Unblock
- Application classification

more accurate.

Existing network usage calculations remain preserved.

---

## 🎨 Phase 6.4 — Final UI Polish

### ✨ Modern Windows Interface
The dashboard received a complete visual refresh.

The interface now provides:

- Cleaner cards
- Better spacing
- Modern typography
- Windows-style icons
- Clear visual hierarchy
- Better status indicators

### 📊 Usage Dashboard
The dashboard clearly separates:

🟢 **Download**

🔴 **Upload**

🔵 **Total Traffic**

### 📈 Usage Over Time
Added a visual traffic chart to make usage patterns easier to understand.

### 🏆 Top Consumers
The monitor highlights applications using the most network traffic.

### 🟢 Monitoring Status
The dashboard clearly shows whether monitoring is active or unavailable.

### 📭 Better Empty States
When there is no network activity, the application explains what is happening instead of displaying an empty screen.

---

## 🔒 Privacy

TechyMads Network Monitor remains designed around local monitoring.

Your network usage information is stored locally on your computer and is not intentionally uploaded to a remote analytics service.

---

## 🧪 Stability

Across these updates, the application received extensive automated testing and regression checks to make sure new features do not break existing monitoring functionality.

---

## 📥 Getting the Latest Version

Download the latest installer from the project's official download link:

**TechyMads Network Monitor**

Check the main GitHub README for the current download and installation instructions.

---

### Built by TechyMads

**TechyMads Network Monitor**  
Monitor your network. Understand your usage. Stay in control.
