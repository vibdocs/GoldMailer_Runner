---
title: Troubleshooting
description: Error message reference table, runtime fixes, and license recovery steps for GoldMailer Runner.
order: 2
draft: false
---

# Troubleshooting

## License & Connection Error Messages

| Message Shown in App | Cause | What to Do |
| :--- | :--- | :--- |
| `⚠ Please enter your License Key.` | License Key field is empty | Enter or paste a valid license key and click **Unlock**. |
| `✕ Invalid License Key. Please check and try again.` | Key does not match or is unauthorized | Double-check the key for typos or extra spaces. |
| `✕ License has expired. Please renew your subscription.` | Subscription/license expired | Renew your license via **vib.tools** or WhatsApp support. |
| `✕ Device limit reached for this license key.` | Maximum bound devices reached | Log out from another PC using the **Logout** button in **Live Logs**. |
| `✕ This license key has been suspended or revoked.` | Key suspended or revoked | Contact support for license status review. |
| `✕ System clock mismatch. Please synchronize your Windows clock.` | Local Windows clock out of sync | Enable automatic time sync in Windows Date & Time settings and retry. |
| `✕ Secure SSL/TLS connection to license server failed.` | TLS certificate verification failed | Check system date/time and ensure no proxy/firewall is intercepting HTTPS. |
| `✕ Cannot reach license server. Check your internet connection.` / `✕ Cannot connect to license server.` | Network or server unreachable | Verify your internet connection and firewall access, then retry. |
| `✕ License server request timed out. Please try again.` | Slow or unstable network | Wait a moment and click **Unlock** again. |
| `✕ Could not close previous license session. Retry when online.` | Offline while closing previous session | Reconnect to the internet and retry. |
| `✕ License configuration file (licenx.config.py) not found.` | Missing `licenx.config.py` | Re-extract or reinstall GoldMailer Runner so `licenx.config.py` sits next to `GoldMailer_Runner.exe`. |
| `✕ Invalid license configuration.` | Corrupted `licenx.config.py` | Reinstall GoldMailer Runner from the official package. |

## Runner Launch & Process Issues
- **Path Required popup on Start:** Click **📁 App Path** in the top-right header of the Dashboard and select `GoldMailer.exe` before clicking **▶ Start**.
- **Custom App Path Cleanup:** Using **Stop & Clear** or **Logout** automatically cleans `session.txt` (and `.profiles` / `tmp` on **Stop & Clear**) in your selected **App Path** folder as well as the default auto-detected folder.
- **Session Paused (`PAUSED ⏸`):** If your session was paused by a remote logout or admin reset, your GoldMailer windows are frozen safely. Re-enter a valid license key on the Activation screen and click **Unlock** to resume.
