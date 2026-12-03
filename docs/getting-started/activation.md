---
title: Activation & Licensing
description: Activating your license key, automatic session persistence, and logging out to move PCs.
order: 5
draft: false
---

# Activation

**Overview:** GoldMailer Runner requires an active license key to unlock the Dashboard.

## Steps to Activate
1. Launch **GoldMailer Runner** (accept the Windows Administrator UAC prompt when asked).
2. On the **DEVICE UNAUTHORIZED** screen, enter your license key in the **License Key** field (or click **📋 Paste** to paste from your clipboard).
3. Click **Unlock** (or press `Enter`).
4. Wait while the app verifies your key with the license server (`Connecting to license server...`).
5. Once verified, the button changes to **✓ Verified**, the status shows **✓ Activated successfully!**, and the main **Dashboard** opens automatically with the **✓ Active** badge in the top bar.

## Saved Session & Non-Destructive Pause
- **Automatic Session Persistence:** Once activated, your valid session is saved locally in `%APPDATA%\GoldMailer_Runner\runner_session.json` for the remaining validation period of your license. Closing and reopening GoldMailer Runner restores your session automatically (`✓ Session restored!`)—even during temporary offline or network interruptions.
- **Pause & Resume on Remote Logout:** If a license is deleted, suspended, logged out from the Admin Panel, or device-reset, GoldMailer Runner pauses open GoldMailer windows and browser tabs (`PAUSED ⏸`) without closing them or stopping the background network bridge. Simply sign in again with a valid key to resume right where you left off.

## Need a License?
- Click **🛒 Buy on vib.tools** to open `https://vib.tools/`.
- Click **💬 WhatsApp (+880 1795-470603)** to contact support directly.

## Logging Out / Moving to Another PC
- Open the **Live Logs** tab and click **Logout** to release your device slot immediately and clear the saved session.
