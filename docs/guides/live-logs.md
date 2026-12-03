---
title: Live Logs
description: Understanding color-coded Live Logs categories, duplicate collapsing, popup alerts, and Logout controls.
order: 5
draft: false
---

# Live Logs

**Overview:** The **Live Logs** tab displays real-time status messages, license events, and system actions in a color-coded viewer.

## Log Categories & Colors
| Tag | Meaning |
| :--- | :--- |
| `[SUCCESS]` | GoldMailer launched or operation succeeded. |
| `[INFO]` | General runtime status updates (initializing, closing). |
| `[AUTH]` | License verification, connection restore, or re-authentication events. |
| `[BRIDGE]` | Local network bridge status (`hosts` entry, certificate setup/cleanup). |
| `[SECURITY]` | Certificate injection or session pause/freeze notifications. |
| `[ASSETS]` | Offline logo/branding asset synchronization. |
| `[WARN]` | Non-fatal warnings (for example, SSL timing warning). |
| `[ERROR]` | Actionable errors (for example, missing `GoldMailer.exe` path). |
| `[SYSTEM]` | Clipboard copies, log actions, and cleanup confirmations. |

Consecutive identical messages are collapsed automatically with a repeat counter such as `(x2)` to keep the log readable.

## Bottom Toolbar Controls
| Button | Purpose |
| :--- | :--- |
| **🔔 Popup: OFF** / **🔔 Popup: ON** | Toggles optional popup notifications for log events (off by default). |
| **Logout** | Signs out from the license server, deletes `session.txt` and your saved local session, and returns to the activation screen. |
| **Clear** | Clears the current text inside the Live Logs viewer. |
| **Copy All** | Copies the entire Live Logs history to your Windows clipboard. |
