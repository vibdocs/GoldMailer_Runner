---
title: Interface Overview
description: Overview of the License Activation screen, Main Tabbed Window, and in-window confirmation popups.
order: 2
draft: false
---

# Interface Overview

**GoldMailer Runner (`v1.1.12`)** has two main screens plus in-window confirmation popups.

## 1. License Activation Screen (`DEVICE UNAUTHORIZED`)
Shown on first launch (when no valid saved session exists), after manual **Logout**, or when a session is paused by a remote license event.

| Element | Purpose |
| :--- | :--- |
| **Status Banner** | Displays `🔒 DEVICE UNAUTHORIZED` and activation instructions. |
| **🛒 Buy on vib.tools** | Opens `https://vib.tools/` in your default browser to purchase a license. |
| **💬 WhatsApp (+880 1795-470603)** | Opens WhatsApp support in your browser. |
| **License Key Input** | Text box for your license key (pressing `Enter` submits). |
| **📋 Paste** | Pastes the license key directly from your Windows clipboard. |
| **Status Message** | Shows live verification feedback (`Checking saved session...`, `Connecting to license server...`, `✓ Activated successfully!`, or error details). |
| **Unlock** | Validates your key and opens the main Dashboard. |

## 2. Main Tabbed Window
Once unlocked, the window displays two tabs at the top:
- **Dashboard** — Primary control panel for selecting `GoldMailer.exe`, choosing `Single` or `Multiple` mode, starting/stopping GoldMailer, and monitoring live status.
- **Live Logs** — Real-time activity log viewer with log tools and the **Logout** button.

## 3. In-Window Confirmation Popups
GoldMailer Runner uses compact in-window overlays instead of external popup windows:
- **Confirm Exit:** Appears when you click the window close (`X`) button.
- **Path Required:** Appears if you click **▶ Start** before selecting `GoldMailer.exe` via **📁 App Path**.
- **Stop Process:** Appears when you click **⏹ Stop** while GoldMailer is running.
- **Stop & Clear All:** Appears when you click **⏹ Stop & Clear** before terminating processes and wiping temporary files.
