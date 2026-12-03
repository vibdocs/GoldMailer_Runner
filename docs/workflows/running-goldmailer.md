---
title: Running GoldMailer (Single & Multiple Mode)
description: How to launch single or multiple GoldMailer windows, stop sessions, and clear temporary runtime files.
order: 2
draft: false
---

# Running GoldMailer (Single & Multiple Mode)

**Overview:** How to launch, manage, stop, and clean up **GoldMailer** from the Runner Dashboard.

**Requirements:**
- Active license unlocked on the **Dashboard**.
- `GoldMailer.exe` downloaded/extracted on your PC (default: `%USERPROFILE%\Downloads\GoldMailer\GoldMailer.exe`).

## Launching GoldMailer (Single Mode)
1. Click **📁 App Path** in the top-right header and select `GoldMailer.exe` (button changes to **📁 Path Selected**).
2. Under **Select Module**, ensure **Single** is selected.
3. Click **▶ Start**.
4. The status pill changes to `RUNNING` (green), the network bridge starts, and `GoldMailer.exe` opens automatically with your credentials pre-filled.

## Launching Multiple Windows (Multiple Mode)
1. Select `GoldMailer.exe` via **📁 App Path**.
2. Under **Select Module**, choose **Multiple**.
3. Click **▶ Start** to launch the first `GoldMailer.exe` window.
4. Click **➕ Add App** in the bottom bar whenever you want to launch an additional `GoldMailer.exe` window.

## Stopping vs. Stop & Clear
- **⏹ Stop:** Stops the running GoldMailer process(es) and shuts down the network bridge (`hosts` entry and temporary certificate removed). Status returns to `STOPPED`.
- **⏹ Stop & Clear:** Stops all GoldMailer instances and targeted GoldMailer Chrome/Chromedriver processes (without touching your personal Chrome browser), and deletes:
  - `session.txt`, `.profiles/`, and `tmp/` inside your GoldMailer folder
  - Temporary local bridge credential cache files
  - Temporary `_MEI*`, `GoldmailerTemp*`, `GMMAILER*`, `scoped_dir*`, `chrome_chrome_url_fetcher_*`, and orphaned UUID `.tmp` files in Windows `%TEMP%`.
  - Status updates to `CLEARED`.
