---
title: Application Settings
description: Configurable Dashboard/Live Logs options and local file locations used by GoldMailer Runner.
order: 2
draft: false
---

# Application Settings

**GoldMailer Runner** stores minimal configuration and keeps all user controls directly on the **Dashboard** and **Live Logs** tabs.

## In-App Controls
| Setting | Location | Options / Behavior |
| :--- | :--- | :--- |
| **App Path** | Dashboard header (**📁 App Path**) | Selects the target `GoldMailer.exe` executable. Must be selected per session before clicking **▶ Start**. |
| **Execution Module** | Dashboard (**Select Module**) | `Single` (1 window) or `Multiple` (multi-window with **➕ Add App**). Locked while running. |
| **Log Popups** | Live Logs (**🔔 Popup: OFF/ON**) | Toggles popup alerts for log events (`OFF` by default). |

## Local Files & Folders Used by Runner
| File / Folder | Purpose |
| :--- | :--- |
| `%APPDATA%\GoldMailer_Runner\runner_session.json` | Stores your saved license session for automatic login on startup. Automatically cleared on **Logout**, expiration, or remote terminal revocation. |
| `<GoldMailer Folder>\session.txt` | Credential pre-fill file created when GoldMailer launches; removed on **Logout** or **Stop & Clear**. |
| `licenx.config.py` (next to `GoldMailer_Runner.exe`) | Read-only license server configuration bundled with the app. Do not delete or move this file. |
