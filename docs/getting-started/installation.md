---
title: Installation
description: How to install GoldMailer Runner, GoldMailer, and Google Chrome 114 via PowerShell or manual ZIP extraction.
order: 3
draft: false
---

# Installation

**Overview:** How to install **GoldMailer Runner (`v1.1.12`)** using the official Vib Apps PowerShell command or manual ZIP extraction.

## Method 1: Quick Install via `get.vib.tools` (Recommended)

1. Right-click the **Start** menu and open **Windows PowerShell** (or **Terminal**).
2. Paste and run the following command:
   ```powershell
   irm "https://get.vib.tools/goldmailer-runner" | iex
   ```
3. The installer verifies the package SHA-256 checksum, extracts **GoldMailer Runner** to `%USERPROFILE%\Desktop\GoldMailer_Runner`, unblocks the files, and launches `GoldMailer_Runner.exe` (accept the Administrator UAC prompt when asked).

> **Note:** When installing GoldMailer Runner standalone, make sure **Google Chrome 114 (`114.0.5735.199`, 64-bit)** and **GoldMailer Core** (`GoldMailer.exe`) are also installed—both are listed under **Companion Tools** on `apps.vib.tools`.

## Method 2: Manual Installation (ZIP)

1. Download `GoldMailer_Runner-v1.1.12-win-x64.zip` from `apps.vib.tools` or the release page and extract it to `%USERPROFILE%\Desktop\GoldMailer_Runner`.
2. Download **GoldMailer Core** (`GoldMailer.zip`) and extract it to a separate folder (for example, `%USERPROFILE%\Downloads\GoldMailer`).
3. Ensure `licenx.config.py` remains in the same folder as `GoldMailer_Runner.exe`.
4. Double-click `GoldMailer_Runner.exe` and accept the Administrator UAC prompt.

**Related:** [First-Time Setup](./first-time-setup.md) | [Activation](./activation.md)
