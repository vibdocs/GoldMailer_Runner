---
title: Session Persistence, Freeze & Resume
description: How GoldMailer Runner preserves your work across restarts, offline drops, and remote license pause events.
order: 3
draft: false
---

# Session Persistence, Freeze & Resume

**Overview:** How GoldMailer Runner protects your running work during temporary internet drops and remote license events.

## 1. Automatic Session Restore Across Restarts
- When you unlock GoldMailer Runner, your session is saved locally in `%APPDATA%\GoldMailer_Runner\runner_session.json`.
- If you close and reopen GoldMailer Runner before your license expires, it automatically restores your session (`✓ Session restored!`) without requiring you to re-enter your key.

## 2. Temporary Internet / Network Interruptions
- If your internet drops temporarily while GoldMailer is running:
  - The top-right license badge changes to `⟳ Syncing` or `● Offline`.
  - **Live Logs** records `[NETWORK] Connection interrupted — Runner stays active in background.`
  - Your running `GoldMailer.exe` windows and browser tabs **continue working uninterrupted**.
  - When internet returns, the badge automatically returns to `✓ Active`.

## 3. Remote Logout / License Pause (Non-Destructive Freeze)
If a terminal license event occurs from the server (`NOT_FOUND`, `LICENSE_DELETED`, `LICENSE_INACTIVE`, `LICENSE_SUSPENDED`, `REVOKED`, `DEVICE_UNBOUND`, `DEVICE_BLOCKED`, `ADMIN_LOGOUT`, or `DEVICE_RESET`):

1. Runner clears your saved local session.
2. Open `GoldMailer.exe` windows and their GoldMailer browser processes are **frozen (paused)** in place—they are **not** killed, and your work/tabs remain open.
3. The Runner window switches back to the Activation screen with the notice:
   `⏸ Session paused (<REASON>). Re-login with a valid key to resume.`
4. Enter a valid license key and click **Unlock**.
5. Runner immediately unfreezes all paused `GoldMailer.exe` and browser windows (`RUNNING`) so you can continue right where you left off.
