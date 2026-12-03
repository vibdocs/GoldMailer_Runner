---
title: Frequently Asked Questions
description: Common answers about Administrator privileges, Chrome 114, session persistence, and device transfers.
order: 3
draft: false
---

# Frequently Asked Questions (FAQ)

### Why does GoldMailer Runner ask for Administrator permission?
GoldMailer Runner manages local network routing (`Windows hosts` file) and local SSL certificates so GoldMailer can run reliably. Administrator (UAC) permission is required for these system actions.

### Why does the installer install Google Chrome 114 and disable Chrome updates?
GoldMailer automation relies on Chrome `114.0.5735.199` compatibility. Newer Chrome versions can cause driver mismatch crashes, so the installer configures Chrome 114 and disables automatic updates.

### Will Stop & Clear close my personal Google Chrome browser?
No. **Stop & Clear** specifically targets only GoldMailer's automation Chrome/Chromedriver processes (`Profile_Data_`) and leaves your personal Chrome windows untouched.

### Do I have to re-enter my license key every time I open GoldMailer Runner?
No. Your valid session is saved locally in `%APPDATA%\GoldMailer_Runner\runner_session.json` and restores automatically on startup until your license expires or you click **Logout**.

### What happens if my internet disconnects while GoldMailer is running?
GoldMailer Runner stays active in the background (`● Offline` / `⟳ Syncing` badge) and does not close GoldMailer. Once your connection returns, the badge switches back to `✓ Active`.

### How do I move my license to a different PC?
Open the **Live Logs** tab and click **Logout** on your current PC first. This releases your device slot so you can activate on the new PC.
