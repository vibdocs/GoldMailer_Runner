# GoldMailer Runner

Windows desktop controller, execution environment, and license manager for **GoldMailer**.

## Key Highlights
- **License Activation & Persistent Sessions:** Secure key verification via LicenX with automatic session restore across restarts.
- **Single & Multiple Window Modes:** Launch a single `GoldMailer.exe` instance or spawn multiple isolated windows concurrently (`Add App`).
- **Non-Destructive Freeze & Resume:** Remote terminal logouts pause running GoldMailer and Chrome windows in place instead of terminating your active work, resuming immediately upon re-login.
- **Offline Resilience:** Temporary network interruptions keep GoldMailer running uninterrupted in the background.
- **Live Logs & One-Click Cleanup:** Color-coded activity logs with copy/clear controls and **Stop & Clear** temporary file cleanup.

## Quick Install
```powershell
irm "https://get.vib.tools/goldmailer-runner" | iex
```
