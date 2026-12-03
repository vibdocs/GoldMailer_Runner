---
title: System Requirements
description: Supported Windows OS, Administrator privileges, Chrome 114, and network port requirements.
order: 2
draft: false
---

# System Requirements

**Overview:** Requirements to install and run **GoldMailer Runner (`v1.1.12`)** and **GoldMailer** smoothly.

## Operating System & Privileges
- **Operating System:** Windows 10 or Windows 11 (64-bit). macOS and Linux are not supported.
- **Administrator Privileges:** Required. GoldMailer Runner automatically requests Windows Administrator (UAC) elevation on startup so it can manage local network routing and security certificates.

## Software & Browser Dependencies
- **Google Chrome 114 (`114.0.5735.199`, 64-bit):** Required by GoldMailer automation. The automated installer installs Chrome 114 and disables automatic Chrome updates so the browser version remains compatible.
- **GoldMailer Core (`GoldMailer.exe`):** Required target application launched and managed by GoldMailer Runner.

## Network & Time Requirements
- **Internet Connection:** Required for initial license activation (`https://ivib.cc`), real-time license status sync, and downloading installer packages.
- **Windows System Clock:** Your PC's date and time must be synchronized accurately. A large clock mismatch triggers a `CLOCK_TAMPERED` error during activation.
- **Available Ports:** Local ports **80** and **443** must be free for the Runner's local network bridge when GoldMailer is running.
