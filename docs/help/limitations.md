---
title: Known Limitations
description: Platform, Administrator privilege, port 80/443, and Chrome 114 constraints for GoldMailer Runner.
order: 4
draft: false
---

# Known Limitations

- **Windows Only:** GoldMailer Runner is built exclusively for Windows 10/11 (64-bit) and relies on Windows-specific APIs (UAC, Registry, Win32 process suspension, Windows `hosts` file, and Windows Certificate Store).
- **Administrator Privileges Required:** Running without Administrator rights is not supported; the app automatically prompts for UAC elevation on startup.
- **App Path Selection Per Session:** **📁 App Path** selection is not persisted across app restarts—you must select `GoldMailer.exe` via **📁 App Path** after opening the Dashboard before clicking **▶ Start**.
- **Single vs. Multiple Mode Lock:** You cannot switch between `Single` and `Multiple` modes while GoldMailer is running; click **⏹ Stop** first to change modes.
- **Port 80 & 443 Availability:** The local network bridge requires ports `80` and `443`. If another local server (such as IIS, Apache, or Nginx) is already bound to those ports, interception may fail.
- **Chrome 114 Dependency:** GoldMailer automation requires Google Chrome 114 (`114.0.5735.199`). Updating Chrome to a newer major version can break browser automation.
