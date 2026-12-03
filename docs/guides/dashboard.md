---
title: Dashboard
description: Guide to the Dashboard header badges, credential copy bar, Single/Multiple mode selector, and launch controls.
order: 4
draft: false
---

# Dashboard

**Overview:** The **Dashboard** tab is your main workspace for configuring, launching, and monitoring **GoldMailer**.

## 1. Header Bar
| Control / Badge | Location | Purpose |
| :--- | :--- | :--- |
| **App Title & Version** | Top-left | Displays `GoldMailer` and the current Runner version (`v1.1.12`). |
| **📁 App Path / 📁 Path Selected** | Top-right | Opens a file picker to select `GoldMailer.exe`. Required before clicking **▶ Start**. |
| **License Connection Badge** | Top-right | Shows real-time server sync status: `✓ Active` (green), `⟳ Syncing` (yellow), or `● Offline` (yellow). |
| **Process Status Pill** | Far top-right | Shows GoldMailer runtime state: `STOPPED` (red), `RUNNING` (green), `PAUSED ⏸` (yellow), or `CLEARED` (red). |

## 2. Credentials Bar
- **User:** Displays `admin` (default Runner user) with a **⎘** button to copy it to your clipboard.
- **License:** Displays your active license key with a **⎘** button to copy it to your clipboard.

## 3. Center Status Display
- Displays the GoldMailer logo flanked by animated Matrix equalizer bars and terminal streams when status is `RUNNING`.
- Animation automatically pauses when the window is minimized to save CPU.

## 4. Select Module (Execution Mode)
Choose how many GoldMailer windows you want to run (locked while GoldMailer is running):
- **Single:** Launches and tracks one `GoldMailer.exe` window.
- **Multiple:** Allows launching multiple independent `GoldMailer.exe` windows simultaneously.

## 5. Bottom Action Bar
| Button | Behavior |
| :--- | :--- |
| **▶ Start** / **⏹ Stop** | Starts GoldMailer (if **📁 App Path** is set) or prompts **Stop Process** to stop running instances. |
| **⏹ Stop & Clear** | Prompts **Stop & Clear All**, stops all GoldMailer/Chrome automation processes, and cleans temporary session/cache files. |
| **➕ Add App** | Visible only while running in **Multiple** mode; spawns an additional `GoldMailer.exe` window. |
