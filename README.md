<div align="center">

<img src=".vibtools/logo.png" alt="GoldMailer Runner Logo" width="112" />

# GoldMailer Runner

**Windows Desktop Controller, Execution Environment & License Manager for GoldMailer**

[![Release](https://img.shields.io/badge/Release-v1.1.12-d91111?style=for-the-badge)](https://docs.vib.tools/goldmailer-runner)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-1e2233?style=for-the-badge&logo=windows)](docs/getting-started/system-requirements.md)
[![Live Docs](https://img.shields.io/badge/Docs-docs.vib.tools-00c23a?style=for-the-badge)](https://docs.vib.tools/goldmailer-runner)
[![License](https://img.shields.io/badge/License-Commercial%20%7C%20Vib%20Tools-f59e0b?style=for-the-badge)](https://vib.tools/)

[Quick Start](docs/getting-started/installation.md) · [User Guide](docs/index.md) · [Dashboard Reference](docs/guides/dashboard.md) · [Troubleshooting](docs/help/troubleshooting.md) · [Get License](https://vib.tools/)

</div>

---

## 3-Second Visual Blueprint

```text
+-----------------------------------------------------------------------+
|  GoldMailer Runner v1.1.12                                 [_] [ ] [X]|
+-----------------------------------------------------------------------+
|  [ Dashboard ]   [ Live Logs ]                                        |
+-----------------------------------------------------------------------+
|  GoldMailer v1.1.12        [📁 Path Selected]  [✓ Active]  [RUNNING]  |
+-----------------------------------------------------------------------+
|  User: admin [⎘]                  License: XXXX-XXXX-XXXX-XXXX [⎘]    |
+-----------------------------------------------------------------------+
|                                                                       |
|           |||  |||  |||   [ GOLDMAILER LOGO ]   |||  |||  |||         |
|                    Live Matrix Status & Telemetry                     |
|                                                                       |
|  Select Module:   (•) Single     ( ) Multiple                         |
+-----------------------------------------------------------------------+
|  [ ⏹ Stop ]           [ ⏹ Stop & Clear ]           [ ➕ Add App ]     |
+-----------------------------------------------------------------------+
```

---

## Why GoldMailer Runner?

| Capability | What It Does | Why It Matters |
| :--- | :--- | :--- |
| **SHA-256 Verified Quick Install** | One-line `get.vib.tools` PowerShell install (`irm "https://get.vib.tools/goldmailer-runner" | iex`) with checksum verification | Safe, instant setup to Desktop with Companion Tools listed on `apps.vib.tools` |
| **Single & Multiple Modes** | Launches a tracked single window or spawns unlimited parallel `GoldMailer.exe` instances via **➕ Add App** | Scale workflows cleanly without freezing the Runner UI |
| **Session Persistence** | Saves validated sessions locally in `%APPDATA%\GoldMailer_Runner\runner_session.json` for automatic startup restore | Skip repetitive key entry on restarts while keeping device slots protected |
| **Non-Destructive Freeze & Resume** | Pauses active GoldMailer & browser windows (`PAUSED ⏸`) on remote license events without killing open tabs | Protects active work until you re-authenticate and resume in place |
| **Offline-Resilient Sync** | Displays real-time badge states (`✓ Active`, `⟳ Syncing`, `● Offline`) and continues running through brief drops | Prevents accidental work interruption during temporary network blips |
| **Precision Stop & Clear** | Terminates only GoldMailer automation processes and cleans temporary caches while leaving personal Chrome untouched | Safe, isolated cleanup without disrupting your personal browser |

---

## Interactive Documentation Hub

<details open>
<summary><strong>🚀 Getting Started — System Requirements, Installation & Activation</strong></summary>

- [Getting Started Overview](docs/getting-started/index.md) — Onboarding checklist for Windows users
- [System Requirements](docs/getting-started/system-requirements.md) — Windows 10/11 (x64), UAC admin rights, Chrome 114, and ports `80`/`443`
- [Installation](docs/getting-started/installation.md) — Automated PowerShell one-liner and manual ZIP extraction
- [First-Time Setup](docs/getting-started/first-time-setup.md) — Launching elevated and selecting `GoldMailer.exe` via **📁 App Path**
- [Activation & Licensing](docs/getting-started/activation.md) — Key verification, session persistence, and moving to another PC

</details>

<details>
<summary><strong>🖥️ User Guides — Interface, Navigation, Dashboard & Live Logs</strong></summary>

- [User Guides Overview](docs/guides/index.md) — Complete UI reference map
- [Interface Overview](docs/guides/interface-overview.md) — Activation screen, tabbed main window, and in-window confirmation popups
- [Navigation](docs/guides/navigation.md) — Moving cleanly across Activation, Dashboard, and Live Logs
- [Dashboard](docs/guides/dashboard.md) — Header badges, credential copy buttons, module selector, and bottom action bar
- [Live Logs](docs/guides/live-logs.md) — Color-coded log categories, duplicate collapsing, popup toggle, and Logout

</details>

<details>
<summary><strong>⚙️ Workflows & Settings — Running Modes, Freeze/Resume & Session Data</strong></summary>

- [Workflows Overview](docs/workflows/index.md) — Step-by-step daily operation guides
- [Running GoldMailer (Single & Multiple Mode)](docs/workflows/running-goldmailer.md) — Launching, spawning extra windows, and Stop vs. Stop & Clear
- [Session Persistence, Freeze & Resume](docs/workflows/freeze-and-resume.md) — Offline resilience and non-destructive pause/resume behavior
- [Settings & Session Data](docs/settings/index.md) — Overview of Runner controls and local storage
- [Application Settings](docs/settings/application-settings.md) — App Path, Execution Module, Log Popups, and `%APPDATA%` session paths

</details>

<details>
<summary><strong>🛠️ Help & Support — Troubleshooting, Error Reference, FAQ & Limitations</strong></summary>

- [Help & Support Overview](docs/help/index.md) — Quick links for resolving runtime or license issues
- [Troubleshooting](docs/help/troubleshooting.md) — Full error message table, causes, and verified recovery steps
- [Frequently Asked Questions](docs/help/faq.md) — UAC elevation, Chrome 114 pinning, personal Chrome safety, and device transfers
- [Known Limitations](docs/help/limitations.md) — Windows x64 requirement, per-session path selection, and port `80`/`443` constraints

</details>

---

## Core Execution & Licensing Flow

```mermaid
flowchart TD
    A["Launch GoldMailer_Runner.exe (Admin UAC)"] --> B{"Saved Session Valid?"}
    B -- "Yes (Auto-Login)" --> D["Main Dashboard (✓ Active)"]
    B -- "No" --> C["Activation Screen (DEVICE UNAUTHORIZED)"]
    C -->|"Enter License Key + Unlock"| D
    D -->|"Select GoldMailer.exe (📁 App Path)"| E{"Select Module"}
    E -- "Single" --> F["▶ Start (1 Window)"]
    E -- "Multiple" --> G["▶ Start + ➕ Add App (Multi-Window)"]
    F & G --> H{"Runtime Event"}
    H -- "Brief Network Drop" --> I["⟳ Syncing / ● Offline (Work Continues)"]
    H -- "Remote License Pause" --> J["PAUSED ⏸ (Windows Frozen Safely)"]
    J -->|"Re-Login with Valid Key"| F & G
    H -- "⏹ Stop / ⏹ Stop & Clear" --> K["Clean Shutdown & Optional Cache Cleanup"]
```

---

## Technical Specifications

| Specification | Details |
| :--- | :--- |
| **Operating System** | Windows 10 / Windows 11 (64-bit) with Administrator privileges (UAC) |
| **Browser Dependency** | Google Chrome 114 (`114.0.5735.199`, 64-bit) |
| **Required Local Ports** | `80` and `443` available for the local network bridge |
| **UI Framework** | Native Windows Desktop UI (`430x370`, minimum `380x340`) |
| **Security & Licensing** | Hardware-bound license verification, TLS verification, saved session persistence, and non-destructive process pause/resume |
| **Live Documentation Portal** | [https://docs.vib.tools/goldmailer-runner](https://docs.vib.tools/goldmailer-runner) |
| **Commercial Portal & Support** | [https://vib.tools/](https://vib.tools/) |

---

<div align="center">
  <sub>Copyright © Vib Tools · Official Public User Documentation for GoldMailer Runner (v1.1.12)</sub>
</div>
