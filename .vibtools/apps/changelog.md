# Release Changelog

## v1.1.12 (2026-12-03)
- **Added:** Local session persistence (`%APPDATA%\GoldMailer_Runner\runner_session.json`) and automatic unexpired session restore on startup.
- **Added:** Non-destructive freeze/resume (`NtSuspendProcess`/`NtResumeProcess`) on remote terminal logout, keeping open GoldMailer windows and the local network bridge alive until re-login.
- **Added:** Strict 4-reason terminal logout filter and non-destructive offline/reconnect handling.
- **Fixed:** Selected App Path cleanup fallback in **Stop & Clear** and **Logout**, plus Tkinter/socket hardening.
- **Security:** Upgraded LicenX SDK to `v1.2.9` with WebSocket real-time support.

## v1.1.07 (2026-10-07)
- **Added:** `Multiple` window execution mode with **Add App** concurrent instance spawning.

## v1.1.06 (2026-10-07)
- **Fixed:** Nuitka build data bundling for `icon.png` and `manifest.json`.
